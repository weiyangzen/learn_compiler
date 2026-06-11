# Research: sources/bpf-next/drivers/s390/char/tape_proc.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/tape_proc.c`
- Purpose: `/proc/tapedevices` seqfile view over registered tape devices.
- Important symbols/config: `tape_proc_show()` formats device identity, block size, state, current op, and medium state; `tape_proc_seq` iterates over a fixed minor-index space.
- Dependencies/integration/risks/study notes: depends on `tape_find_device()`, `tape_state_verbose`, `tape_op_verbose`, and ccw device locks; it is read-only observability glue, not a control path; fixed iteration over `256 / TAPE_MINORS_PER_DEV` reflects the minor-allocation model from core.
