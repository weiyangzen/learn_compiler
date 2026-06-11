# Research: sources/bpf-next/arch/riscv/kernel/copy-unaligned.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/copy-unaligned.S`
- Purpose: low-level unaligned copy primitives using either whole-register loads/stores or byte accesses in fixed 8-unit chunks.
- Important symbols: `__riscv_copy_words_unaligned`, `__riscv_copy_bytes_unaligned`.
- Dependencies: `SZREG`, `REG_L`, `REG_S`, standard calling convention.
- Integration role: optimized helper routines for code paths that must tolerate unaligned addresses and want predictable chunked copying.
- Risks: size is truncated down to a multiple of `8 * SZREG` or `8`, so callers must handle any tail bytes separately.
- Study notes: routines are straight-line unrolled loops; no overlap handling, so semantics are `memcpy`-like, not `memmove`.
