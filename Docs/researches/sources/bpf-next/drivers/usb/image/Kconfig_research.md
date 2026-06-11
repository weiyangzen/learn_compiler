# Research: sources/bpf-next/drivers/usb/image/Kconfig

Source group: `group-003441-4561c2c204fb`
Grouped report: `Docs/researches/groups/group-003441-4561c2c204fb_research.md`

## `sources/bpf-next/drivers/usb/image/Kconfig`
- Purpose: Kconfig menu for legacy USB imaging-class drivers in this directory.
- Important symbols/configuration:
  - `CONFIG_USB_MDC800`: tristate for Mustek MDC800 camera driver; help text documents manual device-node expectation and user-space dependency (`gphoto`).
  - `CONFIG_USB_MICROTEK`: tristate for Microtek X6USB-family scanner driver; depends on `SCSI` because the device is exposed as a SCSI generic device.
- Dependencies:
  - Pure build-time configuration; `USB_MICROTEK` is explicitly gated by `SCSI`.
- Integration role:
  - Feeds the directory `Makefile` object selection and controls whether `mdc800.o` / `microtek.o` are built in or as modules.
- Risks:
  - Help text reflects older userspace/device-node assumptions; operational guidance may be stale even if the config symbol remains valid.
  - `USB_MICROTEK`’s SCSI dependency is easy to miss if only enabling USB-related options.
- Study notes:
  - This file is configuration metadata only; behavior lives in the driver objects named here.
