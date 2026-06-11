# Research: sources/bpf-next/drivers/s390/char/sclp_tty.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_tty.c`
- Purpose: line-mode SCLP tty driver for a single s390 terminal, with static global state for open/close, buffered output, and parsed input delivery into the tty layer.
- Important symbols/config: `sclp_tty_pages`/`sclp_tty_outqueue`/`sclp_ttybuf` implement page-backed output buffering; `sclp_tty_timer` flushes partial lines; `sclp_tty_input()` and the `sclp_eval_*()` chain parse incoming GDS/SCLP message vectors, handle control chars, case switching, EBCDIC conversion, then push into `tty_port`.
- Dependencies/integration/risks/study notes: depends on `sclp`, `sclp_rw`, `ctrlchar`, tty core, and SCLP event registration; output emission is serialized with `sclp_tty_lock` and callback-driven completion; visible risks are heavy reliance on global mutable state, magic protocol constants (`0x30`, `CASE_DELIMITER`), and incomplete init unwind paths after page allocation/registration failures.
