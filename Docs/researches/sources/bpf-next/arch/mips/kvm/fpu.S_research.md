# Research: sources/bpf-next/arch/mips/kvm/fpu.S

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/fpu.S`
- Purpose: assembly save/restore routines for guest FPU register state and FCSR.
- Important symbols/config: `__kvm_save_fpu`, `__kvm_restore_fpu`, `__kvm_restore_fcsr`; `Status.FR` determines whether odd doubles are saved/restored separately.
- Dependencies/integration: relies on `asm-offsets.h` VCPU field offsets, CP0 status access, and is called from higher-level aux-state management in `mips.c`.
- Risks/study notes: comment in `__kvm_restore_fcsr` is critical: notifier code in `mips.c` depends on the exact `ctc1` instruction offset to step over benign FP exceptions.
