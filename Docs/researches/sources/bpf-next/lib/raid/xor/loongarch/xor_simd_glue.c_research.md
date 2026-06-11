# Research: sources/bpf-next/lib/raid/xor/loongarch/xor_simd_glue.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/loongarch/xor_simd_glue.c`
- Glue generator for LoongArch SIMD backends: `MAKE_XOR_GLUES(flavor)` emits inner dispatchers, FPU-guarded wrappers, and `xor_block_template` objects.
- Uses `kernel_fpu_begin()` / `kernel_fpu_end()` rather than inlining SIMD state handling into the raw kernels. Integration role: this is the point where architecture-specific primitives become selectable XOR templates.
