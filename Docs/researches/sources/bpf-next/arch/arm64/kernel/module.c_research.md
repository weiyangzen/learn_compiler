# Research: sources/bpf-next/arch/arm64/kernel/module.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/module.c`
Purpose: arm64 ELF relocation engine for modules plus finalization hooks for alternatives, dynamic SCS patching, and ftrace trampoline init. Important symbols are relocation helpers `reloc_data()`, `reloc_insn_movw()`, `reloc_insn_imm()`, `reloc_insn_adrp()`, main walker `apply_relocate_add()`, and `module_finalize()`. Dependencies include module PLT emitters, text patching for already-formed modules, ELF relocation types, alternative patching, and SCS/ftrace section conventions. Integration role: this is the architecture-specific loader that turns linked module objects into executable kernel code. Risks are relocation overflow handling, mixed data/text patch paths depending on module state, and ADRP erratum workarounds falling back to veneers or failing module load. Study notes: the `enum aarch64_reloc_op` abstraction makes the relocation families much easier to follow.
