# Chunk Research: chunk_50376df135d8_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 19915-22338

## Scope and Role

This chunk is part of a generated AMD GPU NBIO 4.3.0 register shift/mask header. It exposes preprocessor constants for bitfield extraction and construction against PCI/PCIe configuration-space style registers under `BIF_CFG_DEV0_EPF0_VF*_0_*`. The visible API is entirely macro definitions: each register field is represented as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The range starts in the middle of the `BIF_CFG_DEV0_EPF0_VF0_0_LINK_CNTL` register definitions and ends in the middle of `BIF_CFG_DEV0_EPF0_VF3_0_PCIE_UNCORR_ERR_STATUS`. Within the range there are 2,143 `#define` entries, mostly arranged by `//REGISTER_NAME` comment headers.

## API Surface

The chunk provides bitfield constants for four virtual function blocks:

- `VF0`: partial tail of PCIe link control/status and extended capabilities, covering `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, MSI/MSI-X fields, vendor-specific capability fields, AER status/mask/severity/capability/log fields, ARI capability/control fields, and routing data fields.
- `VF1`: a complete block beginning at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp`, including standard PCI config header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/cache/latency/header/BIST, BARs, ROM, capability pointer, interrupt line/pin, min/max latency), PCIe capability fields, MSI/MSI-X fields, vendor-specific enhanced capability fields, AER fields, ARI fields, and router data fields.
- `VF2`: a complete block with the same visible register families and field layout as `VF1`, under the `BIF_CFG_DEV0_EPF0_VF2_0_*` prefix.
- `VF3`: a partial block beginning at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp`, including the standard config header, PCIe capability, MSI/MSI-X, vendor-specific capability fields, and the beginning of AER uncorrectable error status definitions.

Important register families visible in this chunk:

- PCI command/status and identification: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`.
- BAR and expansion-ROM decoding fields: `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, and adapter ID fields.
- PCIe capability and link management: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and their version 2 counterparts.
- MSI and MSI-X programming: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data/mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe extended capability support: vendor-specific capability headers/data, advanced error reporting enhanced capability headers, AER uncorrectable/correctable status, masks, severity, AER capability/control, header logs, TLP prefix logs, ARI capability/control, and router capability/data.

These macros do not define register offsets. They are the companion shift/mask layer expected to be used with address/offset macros from adjacent generated NBIO headers.

## Control Flow

There is no executable control flow in this chunk. The only sequencing is declarative:

1. Register comment header.
2. One or more `__SHIFT` constants.
3. Matching `MASK` constants for the same fields.
4. Repeat for the next register and VF instance.

Consumers are expected to apply these constants in register read/modify/write code, usually by masking raw register values and shifting them into field positions. Any actual hardware access, branching, or synchronization occurs in C files that include this header, not in this chunk.

## State and Data Model

The state modeled here is hardware register state, not software-owned storage. The constants describe stable bit positions and masks for NBIO PCIe configuration and capability registers associated with device 0, endpoint function 0, virtual functions 0 through 3.

The repeated VF blocks imply a generated register schema where each VF has the same logical config-space layout but different macro prefixes. Software must select the correct prefix for the targeted VF; the preprocessor cannot enforce that a `VF1` mask is used only with a `VF1` register offset.

Most values are hexadecimal integer constants with an `L` suffix on masks. Fields include:

- single-bit enable/status flags, such as memory access enable, bus mastering, MSI enable, MSI-X function mask, ECRC enable, and link training state.
- packed multi-bit fields, such as link speed/width, capability IDs, next pointers, class codes, BAR address bits, MSI vector counts, table/PBA offsets, and AER first-error pointer.
- full-width pass-through fields, such as header logs, TLP prefix logs, MSI masks/pending bits, and vendor-specific scratch fields.

## Dependencies and Integration Points

The file is guarded by `_nbio_4_3_0_SH_MASK_HEADER`, so these macros are intended for broad inclusion without multiple-definition risk. In the visible repository, `nbio_4_3_0_sh_mask.h` is included by at least:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`

The chunk depends conceptually on the matching NBIO address/header files for register offsets and on AMDGPU register access helpers for reads/writes. The macro names are also mirrored across other NBIO versions, which suggests this generated layout is part of a larger ASIC-register compatibility strategy.

## Risks and Edge Cases

- Boundary truncation: the chunk begins mid-`VF0_0_LINK_CNTL` and ends mid-`VF3_0_PCIE_UNCORR_ERR_STATUS`; a merged per-file report must reconcile these partial register definitions with adjacent chunks.
- Generated duplication risk: `VF1`, `VF2`, and `VF3` blocks repeat many fields with only the VF number changed. Manual edits would be error-prone, and any generator bug would propagate across multiple VF definitions.
- Prefix mismatch risk: shift/mask constants are not type-safe. Accidentally combining a `VF2` mask with a `VF1` offset would compile and could target the wrong hardware state.
- Width and suffix assumptions: masks use `L` constants. Code that stores them in narrower or signed types could truncate or sign-extend unexpectedly, especially for high-bit masks such as `0x80000000L` and full-width masks.
- Hardware semantics are external: write-one-to-clear, read-only, sticky status, and side-effect behavior cannot be inferred from this header alone. Consumers must rely on register specs and access helpers.
- Capability-chain fields such as `CAP_ID`, `NEXT_PTR`, `CAP_VER`, and extended capability `NEXT_PTR` are only bit descriptions; the chunk does not validate whether the capability list layout is enabled, present, or safe to walk for a given ASIC/runtime mode.

## Unresolved Cross-Chunk References

- Lines before 19915 contain the start of the `VF0` config-space block and the earlier fields of `BIF_CFG_DEV0_EPF0_VF0_0_LINK_CNTL`; this chunk only sees the tail of that register and following VF0 capability definitions.
- Lines after 22338 contain the rest of `BIF_CFG_DEV0_EPF0_VF3_0_PCIE_UNCORR_ERR_STATUS`, including later shifts and masks, followed by the remaining `VF3` AER/ARI/router definitions.
- Register offset definitions for the same `BIF_CFG_DEV0_EPF0_VF*_0_*` registers are outside this `_sh_mask` header and must be correlated with the matching generated offset header.
- Higher-level AMDGPU code that decides when to read or write these VF PCIe configuration fields is outside this chunk; this report can identify the available bitfield API but not the runtime policy.
