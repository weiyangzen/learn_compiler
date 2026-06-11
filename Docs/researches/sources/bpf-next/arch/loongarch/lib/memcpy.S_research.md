# Research: sources/bpf-next/arch/loongarch/lib/memcpy.S

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/memcpy.S`
- Purpose: optimized `memcpy` implementation with generic byte copy, small jump-table cases, and 64-bit fast bulk path.
- Important symbols/config: `memcpy`/`__memcpy` exported; `ALTERNATIVE` selects generic vs fast on `CPU_FEATURE_UAL`; `.noinstr.text` and `_ASM_NOKPROBE` keep this low-level routine instrumentation-free.
- Dependencies/integration: foundational libc-style primitive used broadly across the kernel.
- Risks: assumes non-overlapping regions; fast path preserves first and last 8-byte chunks separately, which is a common optimized pattern but worth checking when studying alignment behavior.
- Study notes: `__memcpy_small` is shared by `memmove` reverse path for small copies.
