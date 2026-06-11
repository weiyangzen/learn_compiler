# Research: sources/bpf-next/drivers/tty/vcc.c

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/vcc.c`
- Sun4v virtual console concentrator driver: maps dynamic tty devices onto VIO/LDC-backed guest/control-domain console channels.
- Important symbols: `struct vcc_port`, global `vcc_table[]`, `vcc_get()/vcc_put()` exclusive/non-exclusive ref scheme, RX/TX timers, `vcc_probe()/vcc_remove()`, tty ops (`open/close/hangup/write/write_room/chars_in_buffer/break_ctl/install/cleanup`), and sysfs attributes `domain`/`break`.
- Risks/study notes: lifetime management is custom and busy-wait based (`udelay` loops around `refcnt`/`excl_locked`), so teardown/open/write races deserve close study. Removal uses synchronous `tty_vhangup()` plus exclusive ref acquisition to fence remaining users before freeing transport state.
