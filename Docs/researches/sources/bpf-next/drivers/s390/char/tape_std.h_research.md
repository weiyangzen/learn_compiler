# Research: sources/bpf-next/drivers/s390/char/tape_std.h

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/tape_std.h`
- Purpose: constants and prototypes for the shared standard tape command layer.
- Important symbols/config: CCW command bytes (`READ_FORWARD`, `WRITETAPEMARK`, `ASSIGN`, `MODE_SET_DB`, etc.), sense-bit masks, `MAX_BLOCKSIZE`, `enum s390_tape_type`.
- Dependencies/integration/risks/study notes: this header is the symbolic vocabulary used by both `tape_std.c` and device disciplines like `tape_3490.c`; it also declares interfaces consumed by frontends/core. One study note: `tape_std_read_backward()` is declared here but no implementation is visible in this subset.
