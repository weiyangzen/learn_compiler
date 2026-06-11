# Research: sources/bpf-next/arch/arm64/include/asm/kvm_asm.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_asm.h`
- Purpose: shared C/assembly interface for arm64 KVM hypervisor entry/exit, SMCCC function numbering, symbol indirection between VHE and nVHE, and EL2 save/restore helpers.
- Key symbols/config: exception codes (`ARM_EXCEPTION_*`), `enum __kvm_host_smccc_func`, `CHOOSE_{VHE,NVHE,HYP}_SYM`, per-CPU symbol helpers, `struct kvm_nvhe_init_params`, `struct kvm_nvhe_stacktrace_info`, and `__kvm_at()` with a custom `__kvm_ex_table`.
- Integration/risk/study: depends on `hyp_image.h`, `insn.h`, `virt.h`, `sysreg.h`; this is a key glue header between host C code and hyp assembly, and symbol-selection rules are easy to misuse, especially around early boot and protected KVM.
