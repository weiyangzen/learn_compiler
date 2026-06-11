# Research: sources/bpf-next/arch/arm64/include/asm/virt.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/virt.h`
Purpose: arm64 hypervisor/hyp-stub interface definitions and helpers for EL2/KVM mode state.

Important symbols/configuration: HVC stub numbers like `HVC_SET_VECTORS`, `HVC_SOFT_RESTART`, `HVC_FINALISE_EL2`; boot mode constants and flags; helpers such as `is_hyp_mode_available()`, `is_hyp_mode_mismatched()`, `is_kernel_in_hyp_mode()`, `has_vhe()`, `is_protected_kvm_enabled()`, `has_hvhe()`, `is_hyp_nvhe()`.

Dependencies/integration: depends on sysregs, cpufeatures, KVM static keys, bootloader-populated `__boot_cpu_mode`, and hyp assembly.

Risks/study notes: many helpers are written so the compiler can dead-strip VHE/NVHE-only code paths. Boot mode checks become subtle once pKVM is initialized because CPUs may later appear to boot at EL1.
