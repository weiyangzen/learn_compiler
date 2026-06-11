# Research: sources/bpf-next/drivers/video/backlight/apple_dwi_bl.c

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/backlight/apple_dwi_bl.c`
- Modern Apple platform backlight driver for DWI-attached controllers, implemented as a tiny MMIO-backed backlight device.
- Important symbols: `DWI_BL_CMD` packs a brightness payload and a `SET_BRIGHTNESS` command type; `DWI_BL_CTL_SEND` is the send strobe mask written after the command; max brightness is 11-bit (`2047`), and brightness readback simply decodes the last command register contents.
- Integration/risk/study notes: depends on a DT-compatible `"apple,dwi-bl"` platform device and one MMIO resource; there is no extra state machine, polling, or fault handling here, so behavior assumes the hardware latches commands synchronously.
