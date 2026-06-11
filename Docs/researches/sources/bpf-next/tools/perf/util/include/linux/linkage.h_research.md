# Research: sources/bpf-next/tools/perf/util/include/linux/linkage.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/include/linux/linkage.h`
- Purpose: tools/perf copy of kernel-style assembly symbol/linkage macros.
- Important symbols: `ASM_NL`, `__ALIGN`, `SYM_ENTRY`, `SYM_START`, `SYM_END`, `SYM_ALIAS`, `SYM_FUNC_START/END`, and typed/PIC alias helpers.
- Dependencies: assembler syntax, ELF symbol type constants like `STT_FUNC`.
- Integration role: provides a consistent macro layer so kernel-derived assembly can assemble in tools/perf with symbol visibility/alignment metadata.
- Risks: macro behavior is simplified versus kernel variants, especially around CFI/typed symbols; assembler portability depends on these defaults being accepted by the toolchain.
- Study notes: relevant when tracing why imported assembly compiles outside the kernel tree.
