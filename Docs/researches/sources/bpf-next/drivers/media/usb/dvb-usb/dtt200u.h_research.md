# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dtt200u.h

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dtt200u.h`
- Purpose: shared constants/header for DTT200U family.
- Important symbols: debug macros `deb_info`/`deb_xfer`; proprietary command codes (`GET_TUNE_STATUS`, `SET_RF_FREQ`, `SET_STREAMING`, etc.); prototype `dtt200u_fe_attach`.
- Dependencies: includes `dvb-usb.h`; commands are consumed by both `dtt200u.c` and `dtt200u-fe.c`.
- Integration role: acts as the protocol definition between the custom frontend logic and the USB transport code in the driver.
- Risks: protocol is “guessed/reverse engineered”; semantics may not be comprehensive.
- Study notes: the read/write command split explains why frontend metrics and streaming/PID controls live in different source files.
