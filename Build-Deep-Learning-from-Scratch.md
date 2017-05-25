# Build Deep Learning Platform from Scratch (Ubuntu Server HWE 16.04.2)
The following packages will be installed:
* (Optional) bcache
* Basic build environment
* Proprietary Nvidia Driver
* CUDA 8.0 and cuDNN 6.0
* Oracle Java 8
* Python 2.7, pip
* OpenBLAS 0.2.19
* Numpy 1.12.1
* OpenCV 3.2
* MxNet (TODO)
* TensorFlow & Keras (TODO)
* Caffe/Caffe2 (TODO)
* VirtualEnv

## (Optional) bcache
Ref: https://yq.aliyun.com/articles/60734

Setup caching device
```
#make-bcache --help
Usage: make-bcache [options] device
        -C, --cache             Format a cache device
        -B, --bdev              Format a backing device
        -b, --bucket            bucket size
        -w, --block             block size (hard sector size of SSD, often 2k)
        -o, --data-offset       data offset in sectors
            --cset-uuid         UUID for the cache set
            --writeback         enable writeback
            --discard           enable discards
            --cache_replacement_policy=(lru|fifo)
        -h, --help              display this help and exit

#make-bcache -C -b 1MiB -w 4KiB --discard --cache_replacement_policy=lru /dev/[caching]
```
Setup backing device
```
#make-bcache -B --writeback -w 4KiB /dev/[backing] --wipe-bcache
```
Register both of the devices
```
#echo /dev/[caching] > /sys/fs/bcache/register
#echo /dev/[backing] > /sys/fs/bcache/register
#ll /sys/fs/bcache/ # get the cache set UUID
#lsblk # check backing device
```
Attach caching to backing
```
#echo [cache set UUID] > /sys/block/bcache0/bcache/attach
#cat /sys/block/bcache0/bcache/state 
```
## Basic build environment
```
sudo apt install build-essential cmake pkg-config gfortran
```
## Install Nvidia Driver
Install the Proprietary GPU Driver. Use the latest official release.
```
sudo add-apt-repository -y ppa:graphics-drivers/ppa
sudo apt -y update
sudo apt -y install nvidia-381 mesa-common-dev freeglut3-dev
```
Make sure it doesn't load the graphic login session
```
sudo systemctl set-default multi-user.target
```
## Install CUDA 8.0 and cuDNN 6.0
```
sudo ./cuda_8.[..].run --tmpdir=/tmp
```
Copy cuDNN to the cuda directories. (make sure those are symlinks)

Add the following links to `.bashrc`
```
export PATH=$PATH:/usr/local/cuda-8.0/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda-8.0/lib64
```
## Install Oracle Java 8
Install Oracle Java with its proprietary binary
```
sudo add-apt-repository -y ppa:webupd8team/java
sudo apt -y update
sudo apt -y install oracle-java8-installer
```
Check Java Compiler version and set default
```
javac -version
sudo apt -y install oracle-java8-set-default
```
## Install Python 2.7, pip, Virtualenv
```
sudo apt -y install python-pip python-virtualenv
```
## OpenBLAS 0.2.19
Install LAPACK
```
sudo apt install liblapacke-dev
```
Make and install (be careful of the prefix)
```
make
sudo make PREFIX=/usr/local/openblas install
```
Add the following to `.bashrc`
```
export PATH=$PATH:/usr/local/openblas/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/openblas/lib
export CPATH=$CPATH:/usr/local/openblas/include
```
## Numpy 1.12.1
Download Numpy (https://github.com/numpy/numpy/releases/tag/v1.12.1)
```
sudo apt install libfftw3-dev
cd numpy
cp site.cfg.example site.cfg
```
Uncomment these lines
```
[openblas]
libraries = openblas
library_dirs = /usr/local/openblas/lib
include_dirs = /usr/local/openblas/include

[fftw]
libraries = fftw3
```
Check configuration, build, install
```
python setup.py config
```
The output should look something like this
```
openblas_info:
  FOUND:
    libraries = ['openblas', 'openblas']
    library_dirs = ['/opt/OpenBLAS/lib']
    language = c
    define_macros = [('HAVE_CBLAS', None)]

  FOUND:
    libraries = ['openblas', 'openblas']
    library_dirs = ['/opt/OpenBLAS/lib']
    language = c
    define_macros = [('HAVE_CBLAS', None)]
```
Then just build and install
```
python setup.py build
sudo python setup.py install
```
## Install OpenCV 3.2
Download:
* https://github.com/opencv/opencv/archive/3.2.0.zip
* https://github.com/opencv/opencv_contrib/archive/3.2.0.zip
Install packages
```
sudo apt install libjpeg8-dev libtiff5-dev libjasper-dev libpng12-dev libavcodec-dev libavformat-dev libswscale-dev libv4l-dev libxvidcore-dev libx264-dev libgtk-3-dev libatlas-base-dev
```
Configure CMAKE
```
cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D WITH_OPENGL=ON \
    -D WITH_CUDA=ON \
    -D ENABLE_FAST_MATH=1 \
    -D CUDA_FAST_MATH=1 \
    -D WITH_CUBLAS=1 \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D INSTALL_PYTHON_EXAMPLES=ON \
    -D INSTALL_C_EXAMPLES=ON \
    -D OPENCV_EXTRA_MODULES_PATH=~/tmp/opencv_contrib-3.2.0/modules \
    -D BUILD_EXAMPLES=ON ..
```

References
* http://withr.me/install-opencv-on-ubuntu-16/
* http://notes.maxwi.com/2017/03/01/ubuntu-compile-opencv2-with-cuda-and-ffmpeg/

## [LAST STEP] Setup Virtualenv
WARNING! Do not setup virtualenv unless you have all the above steps done. Otherwise some libraries refer to *your* local virtualenv python and its pip packages
```
virtualenv ~/.venv
source ~/.venv/bin/activate
```
Set into `bashrc.sh` to make sure pip is always under virtualenv
```
source ~/.venv/bin/activate
export PIP_REQUIRE_VIRTUALENV=true
```