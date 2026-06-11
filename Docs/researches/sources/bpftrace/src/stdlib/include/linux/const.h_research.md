# Research: sources/bpftrace/src/stdlib/include/linux/const.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/const.h`
- Purpose: constant-construction helpers that work in both C and assembly contexts.
- Important symbols: `_AC`, `_AT`, `_UL`, `_ULL`, `_BITUL`, `_BITULL`, `_BIT128`, `__ALIGN_KERNEL`, `__ALIGN_KERNEL_MASK`, `__KERNEL_DIV_ROUND_UP`.
- Dependencies: only `__ASSEMBLY__` split behavior.
- Integration role: shared low-level constant/alignment macros used by UAPI headers and kernel code to avoid type-suffix issues across C/asm boundaries.
- Risks/study notes: `_BIT128` is intentionally unavailable to assembly; alignment macros assume power-of-two-style masks and type-cast `a` to the type of `x`.
