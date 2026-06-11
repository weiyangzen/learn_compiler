# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/Kconfig

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/Kconfig`

- Purpose: Kconfig definitions for AMD KFD/HSA features.
- Important symbols/config: `HSA_AMD` enables the core HSA kernel driver and depends on `DRM_AMDGPU` plus 64-bit-capable architectures; `HSA_AMD_SVM` enables HMM-based shared virtual memory and defaults to `y`; `HSA_AMD_P2P` enables peer-to-peer GPU communication when `PCI_P2PDMA` is available.
- Dependencies: selects `HMM_MIRROR`, `MMU_NOTIFIER`, and for base HSA also `DRM_AMDGPU_USERPTR`; `HSA_AMD_SVM` further depends on `DEVICE_PRIVATE`.
- Integration role: this file controls whether the AMDKFD subtree is built with shared-memory and P2P support, and therefore gates both feature availability and object inclusion elsewhere.
- Risks: Kconfig defaults matter operationally; `HSA_AMD_SVM` defaulting on increases complexity and dependence on HMM/MMU notifier behavior, while P2P availability is deliberately limited by platform support.
- Study notes: treat this as the feature matrix for the KFD code under this manifest. The help text also hints at runtime behavior, especially the `amdgpu.noretry=0` note for page-fault-based memory management.
