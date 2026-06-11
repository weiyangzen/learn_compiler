# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h/chunk-d3bc91de95b5-00001-of-00002_research.md` |
| 2 | 262144-374628 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h/chunk-d3bc91de95b5-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d3bc91de95b5-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`

Partial view of an AMDGPU ASIC register-offset header for NBIO 6.1. The visible code is entirely preprocessor definitions: it maps PCIe/NBIO configuration-space and MMIO register names to numeric offsets, plus separate `*_BASE_IDX` selectors for MMIO address spaces.

Purpose:
- Provides symbolic offsets for AMD NBIO 6.1 PCIe bridge, endpoint, downstream switch, physical function, and virtual function register blocks.
- Lets driver code refer to hardware registers by stable names such as `cfgBIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_CONTROL` or `mmRCC_CONFIG_CNTL` instead of hard-coded hex offsets.
- The header guard is `_nbio_6_1_OFFSET_HEADER`.

Important visible symbol groups:
- `cfgPSWUSCFG0_*`: PCIe upstream switch/bridge config-space offsets, including vendor/device IDs, PCIe capability structures, MSI, AER, lane equalization, ACS, multicast, LTR, ARI, L1 PM substates, and ESM capability fields.
- `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*`: endpoint function 0 and function 1 config-space layouts. These include BARs, MSI/MSI-X, PCIe capabilities, AER, BAR enhanced capabilities, power budget, DPA, ATS, page request, PASID, TPH requester, multicast, LTR, ARI, and SR-IOV.
- `cfgBIF_CFG_DEV0_EPF*_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV vendor-specific capability area, including SR-IOV shadow, interrupt enable/status, reset control, hypervisor/VM mailbox words, framebuffer allocation fields for VF0-VF15, and scheduler fields for UVD, VCE, and GFX.
- `cfgBIF_CFG_DEV0_SWDS0_*`: downstream switch/bridge config-space offsets, with bridge windows, PCIe capabilities, MSI, SSID, AER, lane equalization, and ACS.
- `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through visible `VF15_0_*`: virtual-function config-space offsets. These repeat a reduced endpoint layout: standard PCI config header, BARs, PCIe capabilities, MSI/MSI-X, vendor-specific capability, AER, ATS, and ARI.
- `mmMM_INDEX`, `mmMM_DATA`, `mmPCIE_INDEX`, `mmPCIE_DATA`, `mmSYSHUB_INDEX`, `mmSYSHUB_DATA`: indirect register access portals.
- `mmBIOS_SCRATCH_*` / `mmSBIOS_SCRATCH_*`: scratch registers with base index `1`.
- `mmRCC_*`, `mmEP_PCIE_*`, `mmDN_PCIE_*`, `mmBIF_*`, `mmBUS_CNTL`, `mmINTERRUPT_CNTL*`: NBIF/RCC/BIF MMIO control registers under base index `2`.

Dependencies:
- No C includes or external type dependencies are visible.
- Consumers depend on C preprocessor macros and must pair these offsets with the corresponding register-access helpers and bitfield-mask headers elsewhere.
- `*_BASE_IDX` values are meaningful to the AMDGPU register access layer; visible values are mostly `0`, `1`, and `2`.

Integration role:
- This is low-level hardware ABI documentation encoded as C macros. It sits between generated ASIC register databases and AMDGPU driver implementation.
- Config-space macros use byte-like PCI offsets, including overlapping aliases where the same offset has different meaning depending on MSI mode, for example `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` both at `0x00a8`.
- MMIO macros use register indices plus base-index macros, not full physical addresses in this visible chunk.

Risks:
- Offsets are hardware-contract values; changing names or numeric constants can break register programming, PCIe capability discovery, SR-IOV, interrupt setup, or virtualization behavior.
- Repeated/overlapping offsets are intentional in PCI/MSI layouts and DPA substate packing. Treating duplicates as conflicts during cleanup would be unsafe.
- The file appears generated or table-derived. Manual edits risk desynchronizing it from matching mask/shift headers or ASIC documentation.
- This chunk ends mid-definition at `mmBIF_BACO_EXIT_TIME0`, so the visible file is incomplete and should not be treated as a complete header snapshot.

Study notes:
- Read macro prefixes as address-space clues: `cfg*` for PCI config-space offsets, `mm*` for MMIO/register-index offsets.
- Compare PF and VF sections to understand which capabilities are exposed to physical functions versus virtual functions.
- SR-IOV and GPUIOV-related symbols are concentrated in the endpoint PF sections around `0x0330` and `0x0400`.
- For actual bit meanings, this offset header is insufficient; use the corresponding mask/shift register header if available.

### Chunk 2: `chunk-d3bc91de95b5-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`

Partial header chunk defining AMD NBIO 6.1 register offset macros for DRM GPU driver code. The visible content is table-like preprocessor data: each `mm...` register name maps to a hexadecimal MMIO register offset, usually paired with `..._BASE_IDX`; indirect Syshub registers use `ix...` names and larger absolute-looking offsets.

Important symbol groups:
- BACO/power and VDDGFX registers: `mmBIF_BACO_EXIT_TIMER*`, `mmSMU_BIF_VDDGFX_PWR_STATUS`, `mmBIF_VDDGFX_GFX*_LOWER/UPPER`, `mmBIF_VDDGFX_FB_CMP`.
- Doorbell, HDP flush, ring buffer, mailbox, and GPU IOV sizing registers: `mmBIF_DOORBELL_*`, `mmREMAP_HDP_*_FLUSH_CNTL`, `mmBIF_RB_*`, `mmMAILBOX_INDEX`, `mmBIF_*_GPUIOV_CFG_SIZE`.
- PF/VF duplicated blocks: `mmBIF_BX_PF0_*` and `mmBIF_BX_DEV0_EPF0_VF0` through `VF15` define per-function MM index/data, BME status, atomic error log, doorbell GPA aperture, HDP coherency flush, GPU HDP flush request/done, transaction pending, and mailbox buffers/control/interrupt registers.
- MSI-X vector registers for RCC PF0: `mmRCC_PF_0_GFXMSIX_VECT{0..2}_ADDR_{LO,HI}`, `MSG_DATA`, `CONTROL`, plus `mmRCC_PF_0_GFXMSIX_PBA`.
- GDC and Syshub control registers: `mmNGDC_SDP_PORT_CTRL`, `mmSHUB_REGS_IF_CTL`, `mmBIF_SDMA*_DOORBELL_RANGE`, `mmBIF_IH_DOORBELL_RANGE`, and `ixSYSHUB_MMREG_IND_*`.

Dependencies are purely preprocessor-level: this file exposes constants to C sources that perform register access through AMDGPU/NBIO helpers. No functions, structs, includes, or executable logic are visible in this chunk. The `BASE_IDX` values appear to select register aperture/base tables: many BIF registers use base index `2`, RCC MSI-X uses `3`, and VF MM index/data registers use `0`.

Integration role is hardware ABI critical. Driver code likely includes this generated ASIC register header to avoid hardcoded numeric offsets when programming NBIO/BIF, doorbells, virtualization mailboxes, HDP flushes, MSI-X, power-management, and Syshub indirect registers. The repeated VF0-VF15 definitions expose the same logical PF/VF register set per virtual function.

Risks:
- Numeric offset mistakes would directly target the wrong hardware register.
- The highly repetitive VF blocks are easy to update inconsistently.
- Some PF system defines are commented out while VF equivalents are active; users must choose the correct PF/VF symbol namespace.
- This is chunk 2 of 2 and starts mid-file, so include guards, earlier address blocks, and naming conventions before this region are not visible.

Study notes:
- Treat this as generated register-map source, not hand-authored driver logic.
- Compare symbol suffixes first: `_LOWER/_UPPER`, `_ADDR_LO/_ADDR_HI`, `TRN_DW*`, `RCV_DW*`, and `_BASE_IDX` encode usage patterns.
- For VF-related behavior, the visible VF blocks are structurally identical across VF0-VF15 with only the VF number changing.
