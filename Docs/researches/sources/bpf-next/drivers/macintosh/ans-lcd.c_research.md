# Research: sources/bpf-next/drivers/macintosh/ans-lcd.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/ans-lcd.c`
Purpose: misc `/dev/anslcd` driver for Apple Network Server LCD hardware, doing direct MMIO writes to fixed registers at `0xf301c000`.

Important symbols/configuration: `ANSLCD_ADDR`, `ANSLCD_CTRL_IX`, `ANSLCD_DATA_IX`; tunable delays `anslcd_short_delay`/`anslcd_long_delay`; `anslcd_fops`; ioctls handled in `anslcd_ioctl()`; boot banner `anslcd_logo`; OF gate in `anslcd_init()` requires an `lcd` node whose parent is named `gc`.

Dependencies: miscdevice core, OF lookup, raw MMIO (`ioremap`, `out_8`), userspace access helpers, and ioctl constants from `ans-lcd.h`.

Integration role: exposes LCD writes through `.write` and control commands through `.unlocked_ioctl`; init programs the controller and prints a fixed welcome banner; teardown deregisters and unmaps.

Risks: hard-coded MMIO address rather than DT resource lookup; `__get_user()` return values are ignored in both write and ioctl paths; `ANSLCD_SENDCTRL` relies on NUL-terminated userspace data and comments admit protocol ugliness; no `ioremap()` NULL check before use.

Study notes: command bytes `1/2/3` get long delays, all others short; `ANSLCD_CLEAR` replays a full LCD init sequence, not just clear; file offset advances with each write and is used only as a loop counter.
