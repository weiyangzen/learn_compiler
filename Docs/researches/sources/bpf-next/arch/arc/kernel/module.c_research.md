# Research: sources/bpf-next/arch/arc/kernel/module.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/module.c`
This is ARC’s module-loader backend. It records section-string metadata, applies relocations in `apply_relocate_add()` for `R_ARC_32_ME`, `R_ARC_32`, and `R_ARC_32_PCREL`, and optionally registers `.eh_frame` unwind info during `module_finalize()`. `arc_write_me()` handles middle-endian 32-bit relocation stores. Integration role is essential for loadable module text/data fixups and unwind support. Risks: relocation support is intentionally narrow and assumes module toolchain conventions like `-mlong-calls`; unsupported relocation types fail module load.
