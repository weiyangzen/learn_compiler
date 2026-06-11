# Research: sources/bpf-next/arch/powerpc/lib/crtsavres.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/crtsavres.S`
ABI support thunks for compiler-generated save/restore calls, enabled under `CONFIG_CC_OPTIMIZE_FOR_SIZE`. It provides 32-bit and 64-bit integer GPR save/restore helpers and Altivec vector save/restore helpers used by generated prologues/epilogues. This is low-level runtime support rather than algorithmic code; the study focus is ABI layout and exact stack-slot conventions.
