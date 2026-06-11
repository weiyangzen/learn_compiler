# Research: sources/elfutils/backends/x86_initreg_sample.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/x86_initreg_sample.c`
- Purpose: Shared helper that maps Linux perf x86 register samples into elfutils DWARF register indices.
- Key symbols: `x86_sample_perf_regs_mapping` caches mappings in `Ebl`, compares `perf_regs_mask` against cached state, defines `regs_i386` and `regs_x86_64` lookup tables in perf-enum order, allocates `cached_regs_mapping`, builds `perf_to_regs[]`, and populates mapping entries over `ebl->frame_nregs`.
- Dependencies/integration/risks: Depends on Linux `asm/perf_regs.h` enum ordering and on backend-specific DWARF register order from `{x86_64,i386}_initreg.c`. Integration role is critical for sample-based unwinding. Risks include memory ownership/lifetime of `cached_regs_mapping`, strict reliance on kernel enum stability, and silent partial mappings when mask subsets omit needed registers.
