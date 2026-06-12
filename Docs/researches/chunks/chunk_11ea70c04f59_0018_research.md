# Chunk Research: chunk_11ea70c04f59_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 41528-43998

## Scope

This chunk is part of a generated AMD NBIO 7.0 register shift/mask header. It contains C preprocessor constants only: register field `__SHIFT` values and field `_MASK` values. There are no functions, structs, inline helpers, or executable control flow in this range.

The chunk starts in the middle of `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1` and ends in the middle of `BIF_CFG_DEV0_EPF4_1_MSI_CAP_LIST`. Within the range, it defines 2,118 macros: 1,044 shift macros and 1,074 mask macros.

## APIs And Macro Surface

The public API surface is the macro naming convention used by AMDGPU register access code:

- `REGISTER__FIELD__SHIFT` gives the low bit index of a field.
- `REGISTER__FIELD_MASK` gives the bit mask for the field in the register value.
- Register groups are introduced by comments such as `//BIF_CFG_DEV0_EPF2_1_COMMAND`.
- Address block comments mark PCI function-style blocks, including `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, and `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`.

Major macro families covered:

- Tail of EPF1 GPU IOV vendor-specific metadata:
  - `HVVM_MBOX_DW1` tail masks for per-VF transmit acknowledgements and receive-valid bits.
  - `HVVM_MBOX_DW2` PF transmit acknowledgement and receive-valid bits.
  - `CONTEXT`, `TOTAL_FB`, `OFFSETS`, and per-VF `VF0_FB` through `VF15_FB` framebuffer size/offset fields.
  - Scheduler payload DWORD registers for `UVDSCH_DW0..8`, `VCESCH_DW0..8`, and `GFXSCH_DW0..8`, each exposed as full-width `DWn` fields.
- Complete `BIF_CFG_DEV0_EPF2_1_*` PCI configuration and extended capability masks.
- Complete `BIF_CFG_DEV0_EPF3_1_*` PCI configuration and extended capability masks.
- Partial `BIF_CFG_DEV0_EPF4_1_*` PCI configuration masks from `VENDOR_ID` through the first field of `MSI_CAP_LIST`.

## Register Areas

EPF1 GPUIOV portion:

- `HVVM_MBOX_DW1` encodes 16 virtual-function status pairs. Each VF has `TRN_ACK` and `RCV_VALID` bits. The chunk includes the tail shift for `VF15_RCV_VALID` and all masks for VF0 through VF15.
- `HVVM_MBOX_DW2` exposes PF-level `PF_TRN_ACK` and `PF_RCV_VALID`.
- `CONTEXT` exposes `CONTEXT_SIZE`, `LOC`, and `CONTEXT_OFFSET`.
- `TOTAL_FB` splits total frame buffer accounting into available and consumed 16-bit halves.
- `OFFSETS` stores 8-bit offsets for `UVDSCH`, `VCESCH`, and `GFXSCH`.
- `VF0_FB` through `VF15_FB` repeat the same two-field layout: a low 16-bit size and high 16-bit offset.
- `UVDSCH`, `VCESCH`, and `GFXSCH` scheduler entries are full 32-bit payload DWORDs.

EPF2 and EPF3 PCI config decode blocks:

- Standard PCI header fields: vendor/device IDs, command/status, revision/class/prog-interface, cache-line/latency/header/BIST, BARs, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Power management fields: vendor capability list, PMI capability list, `PMI_CAP`, `PMI_STATUS_CNTL`, `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCI Express capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, device capability/control/status, link capability/control/status, device capability/control/status 2, link capability/control/status 2, and slot cap/control/status 2.
- MSI/MSI-X fields: capability list, message control, message address/data, masks, pending bits, MSI-X table, and MSI-X PBA.
- SATA capability/index/data fields.
- Vendor-specific enhanced capability fields.
- Advanced Error Reporting fields: enhanced cap list, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability control, header logs, and TLP prefix logs.
- BAR enhanced capability fields: BAR1 through BAR6 capability/control pairs.
- Power budget, DPA, ACS, and ARI enhanced capability fields.

EPF4 partial block:

- Starts a third repeated PCI config decode block for `BIF_CFG_DEV0_EPF4_1_*`.
- This chunk covers fields through PCIe link status 2 and slot cap/control/status 2.
- It ends after `BIF_CFG_DEV0_EPF4_1_MSI_CAP_LIST__CAP_ID__SHIFT`; the corresponding `NEXT_PTR` shift and masks are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order:

1. Finish a GPUIOV mailbox/status definition started before this range.
2. Define remaining GPUIOV context, framebuffer allocation, and scheduler DWORD masks.
3. Define full EPF2 PCI config decode field masks.
4. Define full EPF3 PCI config decode field masks.
5. Begin EPF4 PCI config decode field masks.

Any effective control flow is in consumer code that reads or writes these registers, usually by combining a mask with a shift to extract or compose bitfields.

## State Modeled

The macros model hardware-visible register state, not software-owned state:

- SR-IOV/GPUIOV mailbox state between PF/HVVM and VFs.
- Per-VF framebuffer allocation size and offset state for VFs 0-15.
- Scheduler data for UVD, VCE, and GFX scheduling tables.
- PCI configuration-space state for endpoint functions EPF2, EPF3, and part of EPF4.
- PCIe capability, link, power management, interrupt, AER, ACS, ARI, DPA, BAR, and power-budget state.

Several registers are write-sensitive in normal PCIe terms, especially command/control fields, error status fields, interrupt enable/mask fields, BAR control fields, and AER status/mask/severity fields. This header does not encode access policy; it only provides bit layouts.

## Dependencies

Direct dependencies:

- C preprocessor use by AMDGPU/NBIO source files that include this generated header.
- Register-address definitions from neighboring generated headers, typically `nbio_7_0_offset.h` or related NBIO headers, are required to pair these masks with actual MMIO/config-space addresses.
- Consumer code must supply register access primitives and field manipulation helpers.

Semantic dependencies:

- PCI/PCIe configuration-space definitions for standard header, PM capability, PCIe capability, MSI/MSI-X, AER, ACS, ARI, DPA, and related extended capabilities.
- AMD-specific GPUIOV and vendor-specific capability layout definitions.
- Adjacent repeated blocks for EPF0/EPF1/EPF4+ are needed to understand symmetry and any function-specific deviations.

## Risks

- The chunk begins inside `HVVM_MBOX_DW1`; consumers auditing only this chunk would miss most `__SHIFT` definitions for the same register.
- The chunk ends inside `EPF4_1_MSI_CAP_LIST`; the mask pair for `CAP_ID` and the `NEXT_PTR` field live in the next chunk.
- EPF2 and EPF3 are near-identical repeated register blocks. Manual edits or hand-maintained translations risk copy/paste mistakes where a prefix changes but a field layout should remain identical.
- Many fields are status/control bits whose write behavior depends on hardware semantics. Using only masks without the hardware access rules can accidentally clear W1C status bits, enable/disable PCIe features, or corrupt BAR/capability settings.
- Full-width `0xFFFFFFFFL` masks and high-bit masks use `L` suffixes. Consumer code should avoid signedness surprises on platforms or helper macros that treat these constants as signed long.
- Partial and repeated block boundaries matter for generated parsers: comment headings are the only visible register grouping metadata in this header slice.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1`, including earlier per-VF `__SHIFT` definitions before line 41528.
- Previous chunk: likely contains EPF1 GPUIOV interrupt/reset and `HVVM_MBOX_DW0` fields that explain the mailbox protocol paired with `HVVM_MBOX_DW1/DW2`.
- Next chunk: continues `BIF_CFG_DEV0_EPF4_1_MSI_CAP_LIST` with `NEXT_PTR` and mask definitions, then likely the rest of EPF4 MSI/MSI-X and extended capability definitions.
- Other chunks: contain register address offsets matching these shift/mask macros; this chunk alone cannot identify numeric register addresses.
- Consumer-code chunks are needed to determine which of EPF2/EPF3/EPF4 are actively used by AMDGPU paths and whether all exposed fields are read-only hardware descriptions or actively programmed by driver code.
