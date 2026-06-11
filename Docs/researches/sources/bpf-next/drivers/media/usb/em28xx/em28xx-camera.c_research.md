# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx-camera.c

Source group: `group-002253-27b214ffbde3`
Grouped report: `Docs/researches/groups/group-002253-27b214ffbde3_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-camera.c`
- Purpose: webcam sensor detection and minimal initialization for selected Micron and OmniVision sensors on em28xx webcam-class boards.
- Important symbols/configuration:
  - `micron_sensor_addrs[]` and `omnivision_sensor_addrs[]` define probe address sets.
  - `em28xx_probe_sensor_micron()` identifies sensors by matching word reads from registers `0x00` and `0xff`; supported sensor enums set here are `EM28XX_MT9V011`, `EM28XX_MT9M001`, and `EM28XX_MT9M111`.
  - `em28xx_probe_sensor_omnivision()` validates manufacturer ID `0x7fa2`, then product IDs; only `OV2640` becomes a supported enum.
- Initialization flow:
  - `em28xx_detect_sensor()` probes Micron first, then OmniVision, and logs “No sensor detected” on total failure.
  - `em28xx_init_camera()` switches on `dev->em28xx_sensor` and programs bridge clocking / sensor setup:
    - `MT9V011`: instantiates `mt9v011` subdev with platform `xtal`, sets 4.3 MHz xclk, RAW Bayer GRBG input mode.
    - `MT9M001` and `MT9M111`: use local register scripts via `i2c_master_send()` instead of full subdev drivers; set bridge input mode accordingly.
    - `OV2640`: instantiates subdev with SCCB flag, forces active `YUYV 640x480`, sets 24 MHz xclk.
- Dependencies/integration:
  - Uses kernel I2C APIs, V4L2 subdev registration, `media/i2c/mt9v011.h`, and bridge register writes through `em28xx_write_reg()`.
  - Integrates with board detection from `em28xx-cards.c`, which marks some boards `is_webcam` and later calls sensor probing.
- Risks:
  - Two paths are explicitly provisional: `em28xx_initialize_mt9m111()` and `em28xx_initialize_mt9m001()` do not create media-graph sensor entities.
  - Probe logic assumes specific register widths/endianness and ignores return values from the local init write scripts.
  - Resolution handling is incomplete; comments note unsupported dynamic resolution/xclk switching, especially for OV2640 high resolutions and MT9V011 clock sensitivity.
- Study notes: the supported-camera path is narrow. For behavior, correlate sensor enum assignment here with `em28xx_hint_board()` in `em28xx-cards.c`, which can reclassify “unknown” webcam boards after probing.
