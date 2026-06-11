# Research: sources/bpf-next/lib/raid6/mmx.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/mmx.c`
- x86-32 MMX RAID6 syndrome generators with x1 and x2 unroll factors; no XOR-syndrome acceleration is implemented here.
- Depends on `raid6_mmx_constants.x1d`, `kernel_fpu_begin/end`, and MMX availability via `boot_cpu_has(X86_FEATURE_MMX)`. Risk: recovery support is absent (`xor_syndrome = NULL`), so this backend only contributes to generation selection.
