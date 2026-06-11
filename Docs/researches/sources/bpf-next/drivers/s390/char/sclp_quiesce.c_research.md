# Research: sources/bpf-next/drivers/s390/char/sclp_quiesce.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_quiesce.c`
- Purpose: reacts to SCLP quiesce events by wiring machine restart/halt/poweroff handlers to a PSW-based stop path and triggering `ctrl_alt_del()`.
- Important symbols: `do_machine_quiesce()`, `sclp_quiesce_handler()`, `sclp_quiesce_event`.
- Dependencies/integration: registers for `EVTYP_SIGQUIESCE_MASK`; uses architecture shutdown hooks `_machine_restart`, `_machine_halt`, `_machine_power_off`.
- Risks/study notes: the response is intentionally drastic and global; the handler repoints machine-operation callbacks before invoking the normal ctrl-alt-del shutdown path.
