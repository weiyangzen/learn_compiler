# Research: sources/bpf-next/arch/arc/include/asm/entry-arcv2.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/entry-arcv2.h`
ARCv2 interrupt/exception entry/exit macros. It documents the `pt_regs` stack layout, defines `INTERRUPT_PROLOGUE`, `EXCEPTION_PROLOGUE*`, save/restore helpers for auto-saved and manually saved registers, DSP hooks, and current-task helpers. Integration role is critical ABI between hardware traps and C handlers. Risks are extreme: every offset/config option (`CONFIG_ARC_IRQ_NO_AUTOSAVE`, `CONFIG_ARC_HAS_ACCL_REGS`, DSP, `CURRENT_IN_REG`) changes saved state.
