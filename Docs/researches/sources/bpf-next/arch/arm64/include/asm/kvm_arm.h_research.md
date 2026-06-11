# Research: sources/bpf-next/arch/arm64/include/asm/kvm_arm.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_arm.h`
- Purpose: central arm64 KVM architectural constants for EL2 control registers, VTCR/VTTBR math, fault-address handling, and debug/name tables.
- Key symbols/config: extensive `HCR_*` aliases map AArch32-era names onto `HCR_EL2_*`; `HCR_GUEST_FLAGS`, `HCR_HOST_NVHE_FLAGS`, `VTCR_EL2_*`, `ARM64_VTTBR_X()`, `PAR_TO_HPFAR()`, and exception/mode name tables define most of KVM’s stage-2 and trap policy.
- Integration/risk/study: depends on `esr.h`, `memory.h`, `sysreg.h`, `types.h`; the VTCR/VTTBR formulas and page-size-dependent `SL0` mapping are high-value study points because many later headers/functions assume them exactly.
