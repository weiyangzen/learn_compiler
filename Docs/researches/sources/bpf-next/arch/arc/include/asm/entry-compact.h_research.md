# Research: sources/bpf-next/arch/arc/include/asm/entry-compact.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/entry-compact.h`
ARCompact counterpart to the ARCv2 entry macros. It handles manual stack switching, register save/restore, nested interrupt corner cases (`CONFIG_ARC_COMPACT_IRQ_LEVELS`), fake returns from exceptions, and user/kernel stack capture. Integration role is the low-level trap ABI on ARC700-style cores. Risks are nested-interrupt stack correctness and reliance on scratch memory symbols such as `@ex_saved_reg1`.
