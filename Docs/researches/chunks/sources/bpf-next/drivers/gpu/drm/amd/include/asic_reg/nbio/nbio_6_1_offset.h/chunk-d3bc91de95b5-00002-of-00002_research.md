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
