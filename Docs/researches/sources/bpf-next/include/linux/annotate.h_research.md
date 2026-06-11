# Research: sources/bpf-next/include/linux/annotate.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/annotate.h`
- Purpose: objtool annotation macros for inline asm and assembly code, emitting metadata into discard sections for control-flow validation, CET/ENDBR exceptions, livepatch extraction, and related analysis.
- Important symbols: low-level `__ASM_ANNOTATE`; C-side `ASM_ANNOTATE[_LABEL|_DATA]`; user macros like `ANNOTATE_NOENDBR`, `ANNOTATE_RETPOLINE_SAFE`, `ANNOTATE_IGNORE_ALTERNATIVE`, `ANNOTATE_UNRET_BEGIN`, `ANNOTATE_NOCFI_SYM`, `ANNOTATE_DATA_SPECIAL`.
- Dependencies/integration: tied to `CONFIG_OBJTOOL` and `linux/objtool_types.h`; dual-mode support for C inline asm and pure assembly.
- Risks/study notes: these macros intentionally suppress or steer objtool diagnostics, so misuse can hide real control-flow or CFI problems. The disabled-config stubs compile away completely, so correctness cannot rely on runtime effect.
