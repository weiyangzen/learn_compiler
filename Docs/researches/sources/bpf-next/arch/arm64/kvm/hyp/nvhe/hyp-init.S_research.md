# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp-init.S

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp-init.S`
- Purpose: EL2 bootstrap and CPU bring-up/resume assembly, including initial HVC dispatcher, EL2 state setup, MMU enablement, vector installation, and stub-HVC reset flows.
- Important symbols/config: `__kvm_hyp_init` is the idmap vector table entry; `___kvm_hyp_init` programs `MAIR_EL2`, `HCR_EL2`, `VTTBR_EL2`, `VTCR_EL2`, `TTBR0_EL2`, `TCR_EL2`, `SCTLR_EL2`, and `VBAR_EL2`; `kvm_hyp_cpu_entry`/`kvm_hyp_cpu_resume` are PSCI targets; `__pkvm_init_switch_pgd` switches EL2 page tables and stack.
- Dependencies/integration: consumes `struct kvm_nvhe_init_params` offsets, calls C/asm helpers like `__kvm_init_el2_state`, `reset`, and is targeted by PSCI relay code.
- Risks/study notes: this is sensitive to boot EL, `E2H` replay, alternative patching, and BTI/ptrauth features. The stub-HVC paths are ABI/tooling relevant because they keep a minimal callable EL2 interface before full hyp init.
