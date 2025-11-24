# Android File Transfer For Linux (FreeBSD and macOS, too!)

ths changes so far

## repo setup
  ```
  git clone https://github.com/tositrino/android-file-transfer-linux.git
  cd android-file-transfer-linux
  git git remote add upstream https://github.com/whoozle/android-file-transfer-linux.git
  # keep master branch in sync with upstream
  git checkout master
  git merge upstream/master
  git push
  ```

## compiling
  ```
  export LD_LIBRARY_PATH=/opt/local/lib
  export CPATH=/opt/local/include
  cmake -G Ninja -DDESIRED_QT_VERSION=6 -DQt6Widgets_DIR=/opt/local/libexec/qt6/lib/cmake/Qt6Widgets/ -DQt6Network_DIR=/opt/local/libexec/qt6/lib/cmake/Qt6Network/ -DQt6LinguistTools_DIR=/opt/local/libexec/qt6/lib/cmake/Qt6LinguistTools/ ..
  ```