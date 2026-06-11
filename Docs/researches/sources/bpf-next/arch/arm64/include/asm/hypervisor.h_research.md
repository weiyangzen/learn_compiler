# Research: sources/bpf-next/arch/arm64/include/asm/hypervisor.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/hypervisor.h`
Purpose: arm64 hypervisor-service initialization surface. Key symbols: `kvm_init_hyp_services()`, `kvm_arm_hyp_service_available()`, `pkvm_init_hyp_services()`, `kvm_arch_init_hyp_services()`. Depends on Xen and optional pKVM guest support; integrates during hypervisor-service setup. Risks/study: the arch init helper currently only invokes pKVM guest initialization.
