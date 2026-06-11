# Research: sources/bpf-next/drivers/media/usb/dvb-usb/cxusb.h

Source group: `group-002250-3365a0e19e20`
Grouped report: `Docs/researches/groups/group-002250-3365a0e19e20_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/cxusb.h`
- Purpose: Shared definitions for the `cxusb` driver family, including bridge commands, BT.656 parsing constants, debug flags, and private state structures for both generic and Medion-hybrid operation.
- Important symbols:
  - USB bridge commands: `CMD_I2C_WRITE`, `CMD_I2C_READ`, `CMD_GPIO_WRITE`, `CMD_POWER_ON/OFF`, `CMD_STREAMING_ON/OFF`, `CMD_ANALOG`, `CMD_DIGITAL`, etc.
  - Video transport sizing: `CXUSB_VIDEO_URBS`, `CXUSB_VIDEO_URB_MAX_SIZE`, `CXUSB_VIDEO_PKT_SIZE`, `CXUSB_VIDEO_MAX_FRAME_*`.
  - BT.656 markers: `CXUSB_BT656_PREAMBLE`, field/VBI/SAV/EAV masks and values.
  - State structs:
    - `struct cxusb_state`: generic bridge-private state, I2C clients, shared control buffer, GPIO state.
    - `struct cxusb_medion_dev`: extends `cxusb_state` with Medion open-mode tracking and, under `CONFIG_DVB_USB_CXUSB_ANALOG`, all V4L2/video capture state.
    - `struct cxusb_bt656_params`, `struct cxusb_medion_auxbuf`, `struct cxusb_medion_vbuffer`.
  - APIs exported across compilation units: `cxusb_ctrl_msg`, `cxusb_medion_*`.
- Configuration / behavior:
  - Analog support is compile-time optional under `CONFIG_DVB_USB_CXUSB_ANALOG`; stubs are provided otherwise.
  - `cxusb_vprintk` gates Medion/V4L2 debug logging through `dvb_usb_cxusb_debug`.
- Dependencies visible here:
  - Linux USB, I2C, completion, workqueue, mutex/list.
  - V4L2/vb2 framework types.
  - `dvb-usb.h` for core device/adapter definitions.
- Integration role:
  - Defines the ABI contract between `cxusb.c` and `cxusb-analog.c`.
  - The “state must be first member” layout in `struct cxusb_medion_dev` is critical because generic code casts `priv` as `struct cxusb_state *`.
- Risks / caveats:
  - Several arrays in `struct cxusb_state` are sized to 3 but indexed by GPIO constants elsewhere; safety relies on command usage staying within expected small enum space.
  - The compile-time analog stubs return success for `register` but error for `analog_init`; callers must tolerate that configuration split.
- Study notes:
  - This header explains most magic numbers used in both `.c` files.
  - The struct layout and `CONFIG_DVB_USB_CXUSB_ANALOG` split are the two design details worth remembering before reading implementation.
