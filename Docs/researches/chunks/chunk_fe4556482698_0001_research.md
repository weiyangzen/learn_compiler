# Chunk Research: chunk_fe4556482698_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`  
Line range: 1-2467

## Scope And Purpose

This chunk is the opening 1-2467 line segment of the AMD NBIO 2.3 register offset header. It is generated-style C preprocessor data, not executable driver logic. The header publishes numeric offsets for NBIO, BIF/RCC, GDC, MSI-X, and PCI configuration-space registers used by the AMDGPU register access layer.

The file starts with the AMD license and opens the include guard `_nbio_2_3_OFFSET_HEADER` at lines 21-22. The guard is not closed in this chunk. The remainder of this range is macro declarations grouped by generated `addressBlock` comments. Within the requested range there are 2,357 `#define` entries: 630 `mm...` entries, 1,726 `cfg...` entries, and the include-guard macro. The `mm...` register offsets generally come in offset plus `_BASE_IDX` pairs; the chunk contains 315 `_BASE_IDX` definitions using base-index values `0`, `1`, `2`, and `3`.

## Public API Surface

The API exposed by this chunk is entirely preprocessor symbols:

- `mmBIF_BX_PF_MM_INDEX`, `mmBIF_BX_PF_MM_DATA`, and `mmBIF_BX_PF_MM_INDEX_HI` expose the PF MM indirect index/data window at the start of the file.
- `mmSYSHUB_*`, `mmPCIE_INDEX*`, `mmSBIOS_SCRATCH_*`, `mmBIOS_SCRATCH_*`, interrupt-control, and `mmGFX_MMIOREG_CAM_*` macros expose system decode, scratch, interrupt, and GFX MMIO CAM remap registers.
- `mmRCC_BIF_STRAP*`, `mmRCC_DEV0_PORT_STRAP*`, and `mmRCC_DEV0_EPF*STRAP*` expose strap-state offsets for NBIF/RCC device and endpoint-function configuration.
- `mmEP_PCIE_*`, `mmDN_PCIE_*`, and `mmPCIE_*` expose endpoint/downstream PCIe control, interrupt, bus/config, DPA, PME, strap, error, RX, and link-speed registers.
- `mmRCC_DEV0_EPF0_RCC_*` and `mmRCC_*` expose RCC error, BACO, reset, margining, GPUIOV, peer, bus-number, requester-ID, LTR, XDMA, aperture, and link-control registers.
- `mmCC_BIF_BX_*`, `mmBIF_*`, `mmNBIF_GFX_ADDR_LUT_*`, `mmREMAP_HDP_*`, `mmMAILBOX_INDEX`, and related PF mailbox macros expose BIF control, doorbell, HDP flush/coherency, transaction-pending, ring-buffer, GPUIOV sizing, pad-control, and mailbox offsets.
- `mmA2S_*`, `mmS2A_MISC_CNTL`, `mmNGDC_*`, and `mmBIF_*_DOORBELL_RANGE` expose the GDC/A2S/S2A doorbell and power/clock-control surface.
- `mmRCC_DEV0_EPF0_GFXMSIX_VECT[0-3]_*` and `mmRCC_DEV0_EPF0_GFXMSIX_PBA` expose MSI-X vector table and pending-bit-array offsets for EPF0 GFX MSI-X.
- `cfgPSWUSCFG0_0_*` exposes a PCIe upstream switch/configuration-space map, including standard PCI config header fields, PM/PCIe/MSI capabilities, AER, BAR, DPA, ACS, MC, LTR, ARI, L1 PM, ESM, DLF, 16GT PHY, margining, and CCIX/20GT/25GT equalization-related capability offsets.
- `cfgBIF_CFG_DEV0_EPF[0-3]_0_*` exposes repeated PCI configuration-space maps for endpoint functions EPF0 through EPF3. EPF0 and EPF1 include large SR-IOV/GPUIOV and vendor-specific regions; EPF2/EPF3 are smaller function-specific maps with TPH steering-table ranges.
- `cfgBIF_CFG_DEV0_SWDS0_*` exposes the start of a downstream/switch bridge-style PCI config map.
- `cfgBIF_CFG_DEV0_EPF0_VF[0-2]_0_*` exposes the start of repeated virtual-function config-space maps. VF2 is incomplete at the line-2467 boundary.

The paired shift/mask definitions are not in this offset header. Field-level use requires the corresponding NBIO 2.3 shift/mask header and AMDGPU register accessor macros.

## Address-Block Layout

Visible generated address blocks in this chunk are:

- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`, base `0x0`, for PF MM indirect access registers.
- `nbio_nbif0_bif_bx_SYSDEC`, base `0x0`, for system/PCIe index-data windows, scratch registers, BIF interrupt controls, and GFX MMIO CAM windows.
- `nbio_nbif0_syshub_mmreg_syshubdec`, base `0x0`, for `mmSYSHUB_INDEX` and `mmSYSHUB_DATA` aliases.
- `nbio_nbif0_rcc_strap_BIFDEC1`, base `0x0`, for RCC/BIF/dev0/EPF strap registers.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1`, `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, and `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, all base `0x0`, for endpoint, downstream, and downstream-port PCIe control/register groups.
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`, base `0x3480`, for EPF0 RCC PF/VF-decode registers.
- `nbio_nbif0_rcc_dev0_BIFDEC1`, base `0x0`, for common RCC device registers.
- `nbio_nbif0_bif_bx_BIFDEC1`, base `0x0`, for common BIF/BX registers.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, base `0x0`, for PF-specific BIF registers and mailbox buffers.
- `nbio_nbif0_gdc_GDCDEC`, base `0x0`, for A2S/S2A/GDC and doorbell-range registers.
- `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`, base `0x0`, for GFX MSI-X vector/PBA offsets.
- `nbio_pcie0_pswuscfg0_cfgdecp`, `nbio_nbif0_bif_cfg_dev0_epf[0-3]_bifcfgdecp`, `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`, and `nbio_nbif0_bif_cfg_dev0_epf0_vf[0-2]_bifcfgdecp`, all base `0x0`, for PCI configuration-space offset maps.

The same numeric offset may appear under different macro names when different logical views share a config-space location. Examples include MSI fields where 32-bit and 64-bit capability layouts alias the same offsets, DPA substate macros packed into shared dwords in the `mmPCIE_*` area, and repeated config-space field names across EPF/VF instances.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard opened near the top of the file.

The implicit access pattern is external:

1. AMDGPU code includes this offset header and the matching shift/mask header for NBIO 2.3.
2. Direct MMIO users pass `mm...` offsets and companion `_BASE_IDX` macros into generated register accessor helpers.
3. PCI config-space users pass `cfg...` byte offsets to code that targets a specific device/function/VF configuration aperture.
4. Higher-level driver code decides when to touch these registers for PCIe setup, reset/BACO, doorbell routing, GPU IOV, MSI/MSI-X, AER, mailbox, HDP flush, or link/capability management.

No function, loop, condition, data structure initializer, or include of another header appears in this line range.

## State And Data Model

This chunk encodes hardware address state rather than software state:

- MMIO register identity: `mm...` macros map named NBIO/BIF/RCC/GDC registers to register offsets.
- Register-base selector metadata: each `mm..._BASE_IDX` macro tells the accessor layer which NBIO base segment/table entry to combine with the offset. Visible base-index values are `0`, `1`, `2`, and `3`; most MMIO entries in this chunk use base index `2`.
- PCI configuration-space offsets: `cfg...` macros are byte offsets in config-space layouts, not MMIO register addresses. They use standard PCI/PCIe capability offsets such as vendor/device IDs, command/status, BARs, MSI/MSI-X, PM, PCIe, AER, ACS, ATS, PASID, SR-IOV, ARI, LTR, DPA, TPH, and vendor-specific GPUIOV structures.
- Repeated function/VF surfaces: EPF0, EPF1, EPF2, EPF3, SWDS0, and EPF0 VF0/VF1/VF2 maps repeat many common PCI header and capability offsets with different macro prefixes.
- Virtualization state: visible GPUIOV/SR-IOV-related offsets include VF framebuffer-region entries, HV/VM mailbox dwords, interrupt/reset control, total FB, offsets/regions, VF BARs, VF counts/stride/device ID, and per-engine scheduler dword groups.
- Link and power-management state: DPA, PME, LTR, L1 PM substates, 16GT PHY, lane equalization, ESM, CCIX, margining, and TPH steering-table offsets expose PCIe capability state managed elsewhere.

## Dependencies

This header depends only on the C preprocessor. Functional use depends on:

- The matching `nbio_2_3_sh_mask.h` field definitions for bit shifts and masks.
- AMDGPU register access helpers that understand `mm...` offsets and `_BASE_IDX` values.
- PCI config-space access paths that understand `cfg...` offsets and the selected endpoint, downstream switch, or VF aperture.
- ASIC-specific NBIO base-address tables and generated register include conventions in the AMDGPU driver.
- Sibling NBIO headers for other ASIC revisions, where the same logical register names may have different offsets or may be absent.

## Risks And Sharp Edges

- `mm...` and `cfg...` symbols are different address spaces. Treating a config-space byte offset as an MMIO offset, or vice versa, would access the wrong hardware location.
- `_BASE_IDX` values are part of the generated register API. Dropping or ignoring them can break register access even when the numeric offset macro looks correct.
- Many numeric offsets intentionally repeat. Some repeats are aliases across logical views, while others reflect capability-layout overlap such as MSI 32-bit versus 64-bit message fields. Duplicate values are not by themselves duplicates in the API.
- EPF and VF config maps are highly repetitive but not identical. For example, EPF0/EPF1 include larger SR-IOV/GPUIOV regions, while EPF2/EPF3 emphasize smaller capability and TPH steering-table ranges. Mechanical substitution between prefixes can miss real layout differences.
- The chunk starts the file but does not close the include guard, so any parser treating this as a standalone header fragment must account for later chunks.
- Line 2467 stops inside the `cfgBIF_CFG_DEV0_EPF0_VF2_0_*` config-space block. A merged analysis must not assume the VF2 map is complete from this chunk alone.
- This header gives offsets only. Access width, field semantics, reset values, write-one-to-clear behavior, ordering requirements, and lock/poll timing rules are unresolved without the paired masks and driver implementation.

## Unresolved Cross-Chunk References

- The include guard opened here closes later in the file, outside this chunk.
- The `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` address block is incomplete at line 2467. Later lines continue the VF2 map and likely add additional VF maps.
- Field-level register meaning is outside this offset header and must be resolved through the paired shift/mask header and hardware register documentation.
- Runtime consumers are not visible in this chunk. The driver code that maps base indices, selects PF/EPF/VF config apertures, performs MMIO/config reads/writes, and sequences reset/BACO/doorbell/MSI/GPUIOV operations must be researched elsewhere.
- Whole-file register inventory remains incomplete because later chunks may add more config-space blocks, VF repetitions, aliases, and the final include-guard terminator.
