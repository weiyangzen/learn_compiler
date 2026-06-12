# Chunk Research: chunk_a6da85621106_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 26577-28926

## Scope

This chunk is part of a generated AMD NBIO 7.2.0 register-offset header. It contains preprocessor constants for PCI/PCIe configuration-space registers under `BIF_CFG_DEV0` endpoint-function address blocks. The chunk starts inside the tail of the `EPF0` block, contains complete `EPF1` through `EPF5` blocks, and ends inside the early portion of the `EPF6` block.

Visible address blocks:

| Lines | Address block | Base address comment | Macro prefix | Coverage in chunk |
| --- | --- | --- | --- | --- |
| 26577-26587 | previous `EPF0` block | from prior chunk | `regBIF_CFG_DEV0_EPF0_1_...` | Tail only: `GPUIOV_UVD1SCH_DW3_BASE_IDX` through `GPUIOV_UVD1SCH_DW8` |
| 26590-27293 | `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` | `0xfffe12101000` | `regBIF_CFG_DEV0_EPF1_1_...` | Complete block |
| 27296-27675 | `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` | `0xfffe12102000` | `regBIF_CFG_DEV0_EPF2_1_...` | Complete block |
| 27678-28057 | `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` | `0xfffe12103000` | `regBIF_CFG_DEV0_EPF3_1_...` | Complete block |
| 28060-28439 | `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp` | `0xfffe12104000` | `regBIF_CFG_DEV0_EPF4_1_...` | Complete block |
| 28442-28821 | `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp` | `0xfffe12105000` | `regBIF_CFG_DEV0_EPF5_1_...` | Complete block |
| 28824-28926 | `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` | `0xfffe12106000` | `regBIF_CFG_DEV0_EPF6_1_...` | Partial block through `MSI_MSG_ADDR_LO` |

The chunk has 2,326 `#define` lines: 1,163 register-name macros and 1,163 companion `_BASE_IDX` macros. All visible `_BASE_IDX` values are `5`. There are 792 unique hexadecimal offset values, with many intentional aliases where several named fields share the same PCI configuration dword.

## APIs

The public API is a flat preprocessor macro namespace. Each register-style macro maps a symbolic AMD register name to a numeric register offset, and each immediately paired `_BASE_IDX` macro maps the same symbolic name to base-index selector `5`.

Common PCI configuration header macros visible across the complete and partial EPF blocks include:

- Identification and command/status dwords: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`.
- Header and BAR-related fields: `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, `CAP_PTR`.
- Interrupt and capability-list fields: `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MIN_GRANT`, `MAX_LATENCY`, `VENDOR_CAP_LIST`, `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and second-generation `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI/MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, `MSI_MSG_ADDR_LO`, `MSI_MSG_ADDR_HI`, `MSI_MSG_DATA`, `MSI_EXT_MSG_DATA`, mask and pending aliases, plus `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA` where the block is complete enough to include them.
- AER fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, and TLP prefix logs.

`EPF1` is the most feature-rich complete block in this chunk. In addition to the shared PCI/PCIe header, MSI/MSI-X, AER, BAR, power-budget, and DPA macros, it includes:

- Virtual Channel macros: `PCIE_VC_ENH_CAP_LIST`, `PCIE_PORT_VC_*`, `PCIE_VC0_RESOURCE_*`, and `PCIE_VC1_RESOURCE_*`.
- Device serial number macros: `PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST`, `PCIE_DEV_SERIAL_NUM_DW1`, `PCIE_DEV_SERIAL_NUM_DW2`.
- Secondary PCIe and lane equalization macros through `PCIE_LANE_15_EQUALIZATION_CNTL`.
- ACS, ATS, Page Request, PASID, Multicast, LTR, ARI, SR-IOV, TPH requester, Data Link Feature, and 16 GT/s PHY capability macros.
- Vendor-specific GPU IOV scheduler macros continuing through `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW8`.

`EPF2` through `EPF5` expose a narrower repeated capability set. They include standard PCI/PCIe, MSI/MSI-X, vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, ARI, TPH requester, and `PCIE_TPH_ST_TABLE_0` through `PCIE_TPH_ST_TABLE_63`. They also include USB-style compatibility names `SBRN`, `FLADJ`, and `DBESL_DBESLD` at the same dword offset before the PCIe capability list.

The visible start of `EPF6` matches the early shape of `EPF2` through `EPF5`: standard PCI config header, `SBRN`/`FLADJ`/`DBESL_DBESLD`, PCIe capability dwords, and the beginning of MSI capability macros through `MSI_MSG_ADDR_LO`.

## Control Flow

There is no executable control flow in this chunk. The file contributes compile-time constants only. Runtime behavior emerges only in code that includes this header and passes these macros to AMDGPU register access helpers or generated register-access tables.

The only ordering semantics visible here are structural:

- Address blocks are emitted in ascending endpoint-function order: `EPF1`, `EPF2`, `EPF3`, `EPF4`, `EPF5`, then `EPF6`.
- Within each complete block, offsets generally follow PCI configuration-space order from header dwords, through capability lists, enhanced capabilities, vendor-specific regions, and TPH steering table entries.
- Aliased register names share the same offset where the PCI config dword contains multiple fields. Examples visible throughout the chunk include `VENDOR_ID` and `DEVICE_ID` sharing the first dword, `COMMAND` and `STATUS` sharing the next, and `LINK_CNTL` and `LINK_STATUS` sharing one dword.

## State

The state represented by this chunk is static hardware register metadata:

- Macro values are register offsets such as `0x3fff80800400` for `EPF1` `VENDOR_ID` and `0x3fff80801829` for the visible `EPF6` `MSI_MSG_ADDR_LO`.
- Companion `_BASE_IDX` macros all resolve to base index `5`, which is part of the AMD register-addressing scheme used by generated ASIC headers.
- Endpoint-function offset windows advance by `0x400` in the encoded register offset space: `EPF1` starts at `0x3fff80800400`, `EPF2` at `0x3fff80800800`, `EPF3` at `0x3fff80800c00`, `EPF4` at `0x3fff80801000`, `EPF5` at `0x3fff80801400`, and `EPF6` at `0x3fff80801800`.
- The comments give MMIO-style base addresses that advance by `0x1000` per endpoint function from `0xfffe12101000` through `0xfffe12106000`.

No mutable C objects, storage duration, locks, or initialization state are defined in this chunk.

## Dependencies

This chunk depends on the surrounding generated header for include guards, broader macro continuity, and adjacent endpoint-function blocks. It also depends on consumers knowing the AMD register naming convention:

- `reg...` macros name encoded register offsets.
- `_BASE_IDX` macros select the correct base index for register access helpers.
- Multiple macro names can legally map to the same offset because they address fields within the same dword.

The chunk has no local `#include` directives and defines no types or functions. Downstream dependencies are expected to be AMDGPU driver code or generated register helpers that include `nbio_7_2_0_offset.h` and pair these offsets with matching shift/mask definitions from related ASIC register headers.

## Risks

- The chunk boundaries are not semantic boundaries. It begins with a dangling `_BASE_IDX` for `EPF0` `GPUIOV_UVD1SCH_DW3`, whose register macro is defined before this chunk, and ends with `EPF6` `MSI_MSG_ADDR_LO` without its `_BASE_IDX` companion in this chunk.
- Any parser that assumes every register macro and `_BASE_IDX` macro pair are both present inside the same chunk will mis-handle the first and last visible definitions.
- Alias offsets are intentional. Deduplication by numeric value would lose field-level names such as `COMMAND` versus `STATUS`, `DEVICE_CNTL` versus `DEVICE_STATUS`, and several MSI 32-bit/64-bit aliases.
- `EPF1` has a substantially larger capability surface than `EPF2` through `EPF5`; code generation or validation that assumes identical endpoint-function layouts would produce false mismatches.
- The file appears generated. Manual edits risk desynchronizing this offset header from corresponding shift/mask headers or from vendor register databases.
- The very large hexadecimal constants exceed 32-bit width, so consumers must preserve the existing literal form and use types/macros compatible with the rest of the AMDGPU register infrastructure.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to complete the `EPF0` `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3` pair and to describe the full `EPF0` address block that this chunk only closes.
- The following chunk is needed to complete `EPF6` from `MSI_MSG_ADDR_LO_BASE_IDX` onward, including the rest of MSI/MSI-X and later enhanced capabilities.
- Related shift/mask definitions are not present in this offset header chunk; any bitfield-level interpretation must be resolved against companion generated headers.
- Include guards, license/header metadata, and any global comments explaining base-index semantics are outside this line range.
