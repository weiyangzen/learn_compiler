# Research: sources/bpf-next/arch/x86/kernel/machine_kexec_64.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/machine_kexec_64.c`
- Purpose: 64-bit machine-dependent kexec support, including identity page tables, EFI/ACPI/MMIO mappings for next kernel, relocation handoff, and file-based purgatory relocation helpers.
- Key symbols/config: `init_pgtable()`, `init_transition_pgtable()`, `machine_kexec_prepare()`, `machine_kexec_cleanup()`, `machine_kexec()`, `arch_kexec_apply_relocations_add()`, crash-kernel protection helpers, and encryption-related post-alloc/pre-free hooks.
- Dependencies/integration: uses identity mapping builder `kernel_ident_mapping_init()`, EFI/ACPI resource walkers, memory-encryption state, CET disable, debug IDT preparation, file-based kexec loader table `kexec_file_loaders[]`, and crash-kernel resource controls.
- Risks/study notes: kexec is blocked on platforms with `X86_BUG_TDX_PW_MCE`; transition page must exist both ident-mapped and at its current virtual address; relocation logic validates ELF relocation overflow and undefined/common symbols; crash-kernel memory and dm-crypt keys are explicitly protected/unprotected.
