# Research: sources/bpf-next/drivers/s390/char/tape_char.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/tape_char.c`
- Purpose: character-device frontend for tape devices, exposing read/write/ioctl/open/release over the discipline/core request machinery.
- Important symbols/config: `tapechar_setup_device()` registers two minors per tape (`nt...` non-rewinding and `rt...` rewinding); `tapechar_read()` / `tapechar_write()` marshal IDAL buffers around discipline-built CCW requests; `__tapechar_ioctl()` handles `MTIOCTOP`, `MTIOCPOS`, and `MTIOCGET`.
- Dependencies/integration/risks/study notes: depends on `tape_core`, `tape_std`, `tape_class`, IDAL helpers, and Linux tape ioctl structs; write-side correctness depends on `required_tapemarks` bookkeeping and minor-number semantics in release; visible risk is tight coupling to assumed CCW chain layout and residual-count handling.
