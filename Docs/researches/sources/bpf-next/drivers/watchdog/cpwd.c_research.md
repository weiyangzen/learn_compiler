# Research: sources/bpf-next/drivers/watchdog/cpwd.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/cpwd.c`
- Purpose: Legacy Sun CP1400/CP1500 triple-watchdog driver exposing misc devices and Solaris-compatible ioctls, with workarounds for defective PLD interrupt masking on some boards.
- Key symbols/config: global singleton `cpwd_device`, three minors `WD0/1/2`, per-device `miscdevice`, PLD/timer register layout, broken-hardware workaround state `WD_STAT_BSTOP` plus global timer `cpwd_timer`.
- Dependencies/integration: platform OF driver maps shared register block, reads `/options` Open Firmware properties such as `watchdog-enable?`, `watchdog-reboot?`, `watchdog-timeout`; uses custom ioctls (`WIOCGSTAT`, `WIOCSTART`, `WIOCSTOP`) in addition to standard watchdog ioctls.
- Risks/study notes: this is not watchdog-core based; driver is singleton and global-state heavy; `cpwd_write()` uses `iminor(inode)` directly as an index even though other code uses `minor - WD0_MINOR`, so review that path carefully; broken CP1400 support depends on periodic software rearming of “stopped” timers.
