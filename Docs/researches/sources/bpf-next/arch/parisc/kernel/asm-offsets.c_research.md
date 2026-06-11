# Research: sources/bpf-next/arch/parisc/kernel/asm-offsets.c

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/kernel/asm-offsets.c`
Purpose: generates assembly-visible offsets/constants from C types.

Important symbols/configuration:
- Emits offsets for `task_struct`, nested `pt_regs`, `thread_info`, signal frames, `pdc_cache_info`, page-table geometry, hugepage size, and `NUM_PDC_RESULT`.
- `align_frame()` includes frame overhead in exported `PT_SZ_ALGN`.
- Exports PA bitmap positions for `TIF_BLOCKSTEP`, `TIF_SINGLESTEP`, `TIF_32BIT`.

Dependencies/integration:
- Consumed by assembly (`entry.S` includes generated `asm-offsets.h`).
- Depends on many struct definitions and config branches, including compat signal frames.

Risks/study notes:
- This file is the C/assembly contract generator; any stale generated header breaks low-level code badly.
- Especially important for `entry.S` register save/restore correctness.
