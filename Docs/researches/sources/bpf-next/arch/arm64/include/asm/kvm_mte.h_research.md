# Research: sources/bpf-next/arch/arm64/include/asm/kvm_mte.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_mte.h`
- Purpose: assembly-only world-switch helpers for guest/host MTE state in KVM.
- Key symbols/config: `mte_switch_to_guest` and `mte_switch_to_hyp` save/restore `RGSR_EL1` and `GCR_EL1` only when `CONFIG_ARM64_MTE` and `HCR_EL2.ATA` allow guest tag access; otherwise macros collapse to nothing.
- Integration/risk/study: depends on `sysreg.h`; it is tightly coupled to `kvm_cpu_context` offsets (`CPU_RGSR_EL1`, `CPU_GCR_EL1`) and EL2 control flow.
