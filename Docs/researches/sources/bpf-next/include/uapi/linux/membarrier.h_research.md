# Research: sources/bpf-next/include/uapi/linux/membarrier.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/membarrier.h`
- Purpose: Userspace API constants for the `membarrier(2)` syscall, including query, registration, expedited barriers, sync-core, and rseq-related operations.
- Important symbols/deps: `enum membarrier_cmd` is the command bitmask ABI; `enum membarrier_cmd_flag` currently exposes `MEMBARRIER_CMD_FLAG_CPU`.
- Integration/risk/study notes: Semantics are encoded almost entirely in comments, especially registration prerequisites and architecture-dependent support; commands are single-bit flags except `QUERY=0`, so feature probing is essential; study command/registration pairs and the CPU-targeted flag for rseq use.
