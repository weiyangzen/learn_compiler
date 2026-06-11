# Research: sources/bpf-next/arch/powerpc/boot/ops.h

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/ops.h`
Purpose: central bootwrapper API surface. Key symbols: `platform_ops`, `dt_ops`, `console_ops`, `loader_info`, helper inlines (`finddevice`, `getprop`, `setprop`, alias/compat lookup, `malloc`, `fatal`), linker symbol externs, `BSS_STACK`, `partial_decompress()`. Dependencies: `types.h`, `string.h`, global linker-provided sections. Role: this is the integration hub that all platform, DT, console, and loader code shares. Risks/study: many helpers silently no-op when an ops table entry is absent, so missing initialization can fail softly until later.
