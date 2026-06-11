# Research: sources/bpf-next/drivers/s390/char/tape_std.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/tape_std.c`
- Purpose: shared “standard” tape operations for IBM tape devices: assign/unassign, mtop implementations, block read/write request builders, and end-of-volume handling.
- Important symbols/config: `tape_std_assign()` with timeout/cancel logic, `tape_std_terminate_write()`, the many `tape_std_mt*()` commands, and `tape_std_read_block()` / `tape_std_write_block()` which build IDAL-backed CCW chains.
- Dependencies/integration/risks/study notes: depends on `tape_core`, `tape_std.h` command/sense constants, and IDAL buffers prepared by the frontend; recursive `tape_mtop()` composition is common here; visible risks are timeout/cancel corner cases, ignored/softened errors in some positioning commands, and the implicit assumption that `device->char_data.ibs` has already been sized correctly.
