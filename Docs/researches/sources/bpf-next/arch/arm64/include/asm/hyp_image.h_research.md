# Research: sources/bpf-next/arch/arm64/include/asm/hyp_image.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/hyp_image.h`
Purpose: namespace and linker-script helpers for KVM nVHE hyp image sections/symbols. Key symbols: `kvm_nvhe_sym()`, `HYP_SECTION_NAME`, `BEGIN_HYP_SECTION`, `HYP_SECTION`, `KVM_NVHE_ALIAS*`. Depends on whether code is built for `__KVM_NVHE_HYPERVISOR__` and linker-script context; integrates with separate hyp image layout and relocation tooling. Risks/study: section/symbol prefixing is the core isolation mechanism between hyp code and the main kernel namespace.
