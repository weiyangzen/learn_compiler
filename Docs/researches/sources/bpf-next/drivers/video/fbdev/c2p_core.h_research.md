# Research: sources/bpf-next/drivers/video/fbdev/c2p_core.h

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/c2p_core.h`
- Core bit-manipulation primitives for fast C2P conversion: pairwise transpose step `_transp()`, mask generator `get_mask()`, 4-word/8-word transpose routines, and `comp()` for masked word composition.
- Integration role: this is the shared algorithmic kernel used by both `c2p_iplan2.c` and `c2p_planar.c`; the comment explicitly says it assumes big-endian execution.
- Risks/study notes: correctness depends on fixed transpose schedules and endianness; invalid `n`/`m` cases hit `BUILD_BUG()`, so callers are expected to pass only known compile-time-supported values.
