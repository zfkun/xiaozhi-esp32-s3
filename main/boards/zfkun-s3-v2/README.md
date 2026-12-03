# 小智S3 双麦 经典版

## 自动编译

v2.4.2 (不含) 之前
```
python scripts/release.py zfkun-s3-v2
```

v2.4.2 (含) 之后 (需要交互式选择变体)
```
python scripts/build.py zfkun-s3-v2 --zip
```

## 手工编译

0. 修改 `CMakeLists.txt` 文件

增加板子类型
```
...

elseif(CONFIG_BOARD_TYPE_ZFKUN_S3_V2)
    set(BOARD_TYPE "zfkun-s3-v2")
    set(BUILTIN_TEXT_FONT font_puhui_basic_14_1)
    set(BUILTIN_ICON_FONT font_awesome_14_1)

...
```

1. 修改 `Kconfig.projbuild` 文件

增加板子类型
```
choice BOARD_TYPE
    ...

    config BOARD_TYPE_ZFKUN_S3_V2
        bool "小智S3 双麦 (经典)"
        depends on IDF_TARGET_ESP32S3

    ...
```

2. 增加OLED屏幕选择支持

```
choice DISPLAY_OLED_TYPE
    ...

    depends on ... || BOARD_TYPE_ZFKUN_S3_V2

    ...
```

3. 增加 AEC 支持

```
config USE_DEVICE_AEC
    ...

    default n
        depends on USE_AUDIO_PROCESSOR && ( ... || BOARD_TYPE_ZFKUN_S3_V2)

    ...

```

4. 增加专属配置

```
config SD_ENABLE
    bool "Enable SD Card Support"
    default y
        depends on (BOARD_TYPE_ZFKUN_S3_V2)
    help
        开启SD卡支持功能 (开机自动挂载)

config SERVO_ENABLE
    bool "Enable Servo Support"
    default y
        depends on (BOARD_TYPE_ZFKUN_S3_V2 || BOARD_TYPE_ZFKUN_S3_V2_LCD)
    help
        开启舵机控制支持功能 (SG90)

```