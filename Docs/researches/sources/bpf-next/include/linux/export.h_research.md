# Research: sources/bpf-next/include/linux/export.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/export.h`
Public symbol-export macro layer. It emits `.export_symbol` metadata via `___EXPORT_SYMBOL`, handles disabled exports, genksyms, assembly vs C, optional DWARF-ksyms support, default namespaces, GPL-only exports, namespace-specific exports, and module-restricted exports. Dependencies are compiler/linkage/stringify helpers plus build configs like `CONFIG_GENDWARFKSYMS`. Integration is every `EXPORT_SYMBOL*()` site in the kernel. Risk is build-pipeline coupling: these macros serve the compiler, assembler, fixdep, genksyms, and module loader simultaneously, so seemingly small changes alter binary metadata formats.
