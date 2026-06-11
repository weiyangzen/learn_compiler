# Research: sources/bpf-next/arch/sparc/kernel/unaligned_64.c

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/unaligned_64.c`
- Purpose: richer sparc64 unaligned/emulation layer covering integer accesses, ASI-aware byte order, `POPC`, `LDF/STQ`, no-fault loads, and special misaligned FP load/store traps.
- Important symbols/config: `decode_asi()`, `compute_effective_address()`, `kernel_unaligned_trap()`, `handle_popc()`, `handle_ldf_stq()`, `handle_ld_nf()`, `handle_lddfmna()`, `handle_stdfmna()`.
- Dependencies/integration: used directly from trap handlers in `traps_64.c`, relies on `una_asm_64.S`, FPU save/restore helpers, `sun4v_data_access_exception()`/`spitfire_data_access_exception()`, and thread flags like `TIF_32BIT`.
- Risks/study notes: ASI normalization and endian fixups are easy places for subtle bugs. This file also bridges multiple trap classes: illegal instruction emulation, unaligned access, and no-fault alternate-space semantics.
