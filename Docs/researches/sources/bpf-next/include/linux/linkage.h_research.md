# Research: sources/bpf-next/include/linux/linkage.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/linkage.h`
Core C/assembly linkage/annotation header. It defines `asmlinkage`, syscall aliasing helpers, page-aligned section annotations, and a large set of assembly symbol macros (`SYM_FUNC_START/END`, `SYM_CODE_*`, `SYM_DATA_*`, aliases, inner labels) that encode ELF type/linkage/alignment consistently across architectures.

This is binary-tooling relevant because objtool, assembler, linker scripts, and syscall weak aliases all depend on these annotations. Risks are mostly misuse: deprecated macros still exist, behavior differs under `__ASSEMBLY__`, and wrong symbol annotations can break stack validation/debug info or exported symbol metadata.
