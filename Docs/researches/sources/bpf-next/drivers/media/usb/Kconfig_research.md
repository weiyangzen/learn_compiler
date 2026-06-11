# Research: sources/bpf-next/drivers/media/usb/Kconfig

Source group: `group-002242-3a369d061dd8`
Grouped report: `Docs/researches/groups/group-002242-3a369d061dd8_research.md`

## `sources/bpf-next/drivers/media/usb/Kconfig`
- Purpose: top-level Kconfig menu structure for media USB adapter drivers.
- Important symbols/configuration: `MEDIA_USB_SUPPORT` menuconfig; conditional grouping by feature area (`MEDIA_CAMERA_SUPPORT`, `MEDIA_ANALOG_TV_SUPPORT`, `MEDIA_DIGITAL_TV_SUPPORT`, `MEDIA_SDR_SUPPORT`); `source` lines include per-subdirectory Kconfig files such as `airspy`, `em28xx`, `dvb-usb-v2`.
- Dependencies: global Kconfig symbols `USB`, `MEDIA_SUPPORT`, `I2C`, and media capability toggles.
- Integration role: controls which USB media driver subtrees become configurable in kernel builds.
- Risks: visibility of submenus is heavily gated, so driver options may appear “missing” if prerequisite top-level media options are off.
- Study notes: useful for tracing how `CONFIG_USB_AIRSPY` becomes selectable.
