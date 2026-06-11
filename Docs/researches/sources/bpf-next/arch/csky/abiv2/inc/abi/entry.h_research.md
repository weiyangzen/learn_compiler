# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/entry.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/entry.h`
- Purpose: ABI v2 exception/ftrace/context-switch assembly macros and MMU boot setup.
- Key symbols: `SAVE_ALL`, `RESTORE_ALL`, `SAVE_REGS_FTRACE`, switch-stack macros, MMU register macros, `SETUP_MMU`.
- Dependencies/integration: foundational for trap entry, ftrace regs capture, scheduler context switch, and MMU bring-up.
- Risks: very high; stack frame size is fixed at 152 bytes, optional HILO save blocks alter layout, and MMU bootstrap path depends on page-offset config.
- Study notes: this is the core low-level ABI-v2 execution model.
