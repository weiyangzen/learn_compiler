# Research: sources/bpf-next/drivers/gpu/drm/amd/include/amd_pcie.h

Source group: `group-001452-c9f29e5cf6e7`
Grouped report: `Docs/researches/groups/group-001452-c9f29e5cf6e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/amd_pcie.h`
Purpose: shared PCIe capability bit definitions for driver-side and ASIC-side link speed/width support masks.

Important symbols/configuration: separate masks for system/driver capability bits (`CAIL_PCIE_LINK_SPEED_SUPPORT_*`, `CAIL_PCIE_LINK_WIDTH_SUPPORT_*`) and ASIC hardware capability bits (`CAIL_ASIC_*`). `AMDGPU_DEFAULT_PCIE_GEN_MASK`, `AMDGPU_DEFAULT_PCIE_MLW_MASK`, and `AMDGPU_DEFAULT_ASIC_PCIE_MLW_MASK` define default allowed generations/widths.

Dependencies: none visible beyond the preprocessor.

Integration role: common bit encoding used by power management / PCIe negotiation helpers. The split between upper 16 bits and lower 16 bits is intentional and later consumed by helper code.

Risks: consumers must preserve the mask partitioning correctly; mixing system and ASIC masks would yield wrong capability interpretation. The defaults already encode policy, not just hardware fact, so using them blindly changes behavior.

Study notes: link speed and lane-width support are represented as bitmaps rather than raw numeric maxima, enabling fallback logic to choose alternate supported values.
