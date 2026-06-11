# Research: sources/bpf-next/arch/loongarch/kernel/module.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/module.c`
Purpose: LoongArch module relocation engine and finalization hooks. Important symbols are `apply_relocate_add`, many `apply_r_larch_*` handlers, relocation stack helpers for SOP relocations, and `module_finalize`; finalization also applies alternatives, ORC unwind init, and ftrace trampoline initialization. Dependencies include LoongArch relocation encodings, instruction field layouts, PLT/GOT emitters from `module-sections.c`, and alternative/unwind subsystems. Integration role: converts ELF RELA records into patched module text/data with LoongArch-specific relocation semantics. Risks/study notes: SOP relocation handling is stack-machine based and sensitive to relocation ordering; PCADD_LO12 pairing logic searches for corresponding HI20 relocation with somewhat unusual matching and deserves careful review for edge cases.
