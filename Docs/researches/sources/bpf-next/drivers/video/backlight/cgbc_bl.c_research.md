# Research: sources/bpf-next/drivers/video/backlight/cgbc_bl.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/cgbc_bl.c`
CGBC platform backlight driver wrapping a Congatec board controller PWM command in the Linux backlight API. Key symbols are `CGBC_CMD_BLT0_PWM`, `BLT_PWM_DUTY_MASK`, `struct cgbc_bl_data`, and `cgbc_bl_update_status()`, which round-trips current PWM settings so only duty-cycle bits change while polarity/frequency are preserved. Dependency surface is the parent `cgbc-core` MFD (`cgbc_command()`), `backlight_device`, and platform-driver plumbing; integration is as a child device named `cgbc-backlight`. Risk/study note: brightness is exposed as `0..100` while hardware mask is only 7 bits, and update verifies by rereading reply byte 0, so protocol semantics of the returned payload are important.
