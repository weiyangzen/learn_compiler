# Research: sources/bpf-next/drivers/macintosh/ans-lcd.h

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/ans-lcd.h`
Purpose: tiny ioctl command definition header shared by the ANS LCD driver.

Important symbols/configuration: `ANSLCD_CLEAR`, `ANSLCD_SENDCTRL`, `ANSLCD_SETSHORTDELAY`, `ANSLCD_SETLONGDELAY`.

Dependencies: none beyond inclusion from the driver.

Integration role: defines the userspace ABI expected by `anslcd_ioctl()`.

Risks: values are plain small integers, not `_IO*()`-encoded ioctl numbers, so ABI typing/size checking is absent.

Study notes: delay-setting ioctls are privileged in the implementation, but that policy lives in `ans-lcd.c`.
