# Chunk Research: chunk_2503172ef76f_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 39262-41698

## Scope And Role

This chunk is part of a generated AMD NBIO 4.3.0 register shift/mask header. It exports C preprocessor constants for PCI/PCIe configuration-space register fields under `BIF_CFG_DEV0_EPF0_*`, mainly for SR-IOV virtual functions. The local API is macro-only: each field is represented by a `__SHIFT` constant and a matching `_MASK` constant used by downstream register helpers to pack or extract bitfields.

The range begins inside the tail of the `BIF_CFG_DEV0_EPF0_VF3_PCIE_CORR_ERR_STATUS` group, then completes the remaining VF3 AER/header-log/ARI field macros. It contains complete `nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp`, `vf5`, and `vf6` address blocks, and then starts the `vf7` block from legacy PCI header fields through `BIF_CFG_DEV0_EPF0_VF7_LINK_CAP`. The chunk ends before `VF7_LINK_CNTL`, so the VF7 PCIe capability block is incomplete here.

## Exported API Surface

The exported API consists of 2,146 `#define` entries. Visible macro families include:

- Partial VF3 AER and ARI fields: corrected error status/mask, advanced error capability/control, header log and TLP prefix log DWORDs, ARI enhanced capability list, ARI capability, and ARI control.
- Complete VF4, VF5, and VF6 configuration headers: vendor/device IDs, command/status, revision/class/interface fields, cache line/latency/header/BIST, BAR1-BAR6, CardBus CIS pointer, subsystem adapter IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Complete VF4-VF6 PCIe capability fields: PCIe capability list/capability, device capability/control/status, link capability/control/status, second-generation device and link capability/control/status groups, MSI and MSI-X capability registers, vendor-specific enhanced capability registers, PCIe AER enhanced capability list, uncorrectable/correctable error status/mask/severity, AER capability/control, header logs, TLP prefix logs, and ARI capability/control.
- Partial VF7 configuration header and PCIe capability fields: the same initial PCI header and early PCIe capability groups through `BIF_CFG_DEV0_EPF0_VF7_LINK_CAP`.

The complete VF4-VF6 blocks repeat the same field layout with only the virtual-function number changed. This regularity is important for generated consumers or audits that compare VF instances.

## Control Flow

There is no executable control flow in this chunk. Ordering is declarative:

- Register comment lines identify a register group.
- A run of `__SHIFT` definitions gives bit positions.
- A run of `_MASK` definitions gives field masks.
- Address block comments mark virtual-function configuration-space blocks.

Runtime control flow is indirect. Code that includes this header supplies these macros to helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, or `WREG32_SOC15` against companion offset macros. The branch decisions and MMIO/config-space accesses live in NBIO, PCIe, SR-IOV, and SMU code, not in this header.

## State And Data Model

This chunk introduces no mutable C state. It describes hardware state layout for PCI/PCIe configuration registers:

- `__SHIFT` values are least-significant bit positions.
- `_MASK` values are bit masks, usually `L`-suffixed hexadecimal constants sized to 8, 16, or 32-bit register fields.
- Full-register log fields such as `PCIE_HDR_LOG*` and `PCIE_TLP_PREFIX_LOG*` expose `0xFFFFFFFFL` masks at shift `0x0`.
- Multi-bit fields encode PCIe capability values such as payload size, read request size, link speed/width, ASPM/power-management state, DRS signaling control, MSI vector count, table sizes, BAR indicators, AER first error pointer, and ARI next function/function group values.

The affected hardware state, when used by consumers, includes VF command/status enable bits, BAR apertures, ROM base fields, interrupt configuration, PCIe error reporting, link capability/status/control metadata, MSI/MSI-X configuration, AER logs, TLP prefix/header capture, and ARI virtual-function routing metadata.

## Dependencies And Consumers

The macros depend on companion generated offset headers for register addresses. For this same ASIC generation, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h` provides matching `regBIF_CFG_DEV0_EPF0_VF*_*` addresses and base indices, for example VF4 at `regBIF_CFG_DEV0_EPF0_VF4_VENDOR_ID` and VF7 link-control offsets after this chunk. Related NBIF-generated offset and shift/mask files also contain corresponding config-space names.

Direct include users found in this tree are:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, which includes both `nbio_4_3_0_offset.h` and this shift/mask header for NBIO register programming.
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`, which include this header for SMU/NBIO register field definitions.

The visible chunk does not show direct use sites for these specific VF4-VF7 macros, but their naming and layout make them available to generic register helper macros and any code that reads or writes SR-IOV VF PCIe config fields.

## Risks

- The chunk starts mid-register. The first visible line is a `VF3_PCIE_CORR_ERR_STATUS` field after earlier fields from the same register were defined in the previous chunk, so per-register analysis must merge backward.
- The chunk ends mid-VF7 block. `VF7_LINK_CAP` masks are present, but `VF7_LINK_CNTL` starts after line 41698, so any VF7 PCIe capability summary is incomplete without the next chunk.
- Generated register headers are brittle: a wrong shift, mask, suffix, or spelling still compiles but can cause incorrect hardware field updates.
- Many VF4-VF6 definitions are near-identical. Instance copy/generation mistakes can be hard to detect because the compiler cannot validate that a VF5 mask matches VF5's register offset rather than another VF instance.
- PCIe error-status, mask, and severity fields are semantically different but mechanically similar. Confusing `*_STATUS`, `*_MASK`, and `*_SEVERITY` macros in consumers can alter error reporting instead of observing it.
- AER header and TLP prefix log registers are full-width fields. Consumers need external PCIe/AER semantics for capture and clear behavior; this header encodes only bit positions.
- MSI/MSI-X and BAR fields affect interrupt delivery and memory aperture interpretation. Incorrect masks can create failures that are only visible under SR-IOV, virtualization, or specific PCIe topology conditions.

## Unresolved Cross-Chunk References

- Previous chunk must provide the start of `BIF_CFG_DEV0_EPF0_VF3_PCIE_CORR_ERR_STATUS` and earlier VF3 AER groups, especially the missing leading status fields before line 39262.
- Previous chunks likely contain complete VF0-VF3 address blocks; the whole-file report should compare their layouts with the complete VF4-VF6 blocks here.
- Next chunk must complete `BIF_CFG_DEV0_EPF0_VF7_LINK_CNTL` and the rest of VF7's PCIe capability, MSI/MSI-X, AER, log, and ARI fields.
- Companion offset headers are required to bind these masks to actual register addresses; this chunk alone cannot identify MMIO/config-space access paths.
- Whole-file analysis should connect these VF blocks with any SR-IOV enablement and VF enumeration code that may dynamically choose VF register instances.
