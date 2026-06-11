## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 7.9.0. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, or update MMIO/SMN/PCIe register values without hard-coded bit positions.

Important symbol groups visible here:

- AID/VF/PF base address fields: `AID*_VF*_BASE_ADDR`, `AID*_XCC*_VF*_BASE_ADDR`, `AID*_PF_BASE_ADDR`. Most are 16-bit masks, with notable wider masks like `AID0_XCC0_VF6_BASE_ADDR_MASK` and `AID0_XCC0_VF7_BASE_ADDR_MASK` at `0x0001FFFFL`.
- RRMT and partitioning: `NBIF_RRMT_CNTL` exposes `PARTITION_MODE`, `AID_DIE_ID`, `RRMT_ENABLE`, and invalid-address high bits.
- Doorbell and interrupt controls: `BIFC_DOORBELL_ACCESS_EN_*`, `BIF_BX1_BIF_DOORBELL_CNTL`, `BIF_BX1_BIF_DOORBELL_INT_CNTL`, `BIF_BX1_INTERRUPT_CNTL`, and `BIF_SELFRING_*` configure doorbell access, monitoring, interrupt status/clear/disable, and interrupt vector IDs.
- PCIe/RCC controls: `RCC_DWN_*`, `RCC_DWNP_*`, `RCC_EP_*`, and `RCC_DEV*` groups cover endpoint/downstream PCIe error reporting, link speed straps through Gen5, LTR/PME/DPA, requester IDs, AER header-log timeout bits, hidden config decoding, and RX ignore/error behavior.
- DMA, BME, PASID, atomic, and attribute controls: `BIFC_DMA_ATTR_OVERRIDE_*`, `BIFC_DMA_ATTR_CNTL2_DEV0`, `BIFC_BME_ERR_LOG_*`, `BIF_ATOMIC_ERR_LOG_DEV0_F*`, `BIF_PASID_ERR_*`, and `BIFC_PASID_CHECK_DIS`.
- SMN/SDP/GMI control: `SMN_MST_*`, `BIFC_SDP_CNTL_*`, `NBIF_*_VWR_*`, `BIF_GMI_WRR_WEIGHT*`, pool-credit allocation registers, and A2S control/tag/mapping registers.
- Power management and low-power behavior: `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `BIFC_EARLY_WAKEUP_CNTL`, `BIF_BX1_BACO_CNTL`, and BACO exit timers.
- Indexed access and scratch/register windows: `BIF_BX1_PCIE_INDEX/DATA`, `BIF_BX_PF1_MM_INDEX/DATA`, BIOS/SBIOS/driver/FW scratch registers, GFX MMIO CAM entries, and NBIF GFX address LUT entries.

Dependencies are purely preprocessor-level: this header contributes constants and does not include functions, types, or direct code execution in the visible chunk. It is expected to be included alongside address headers and AMDGPU register access helpers that know how to read/write the corresponding registers.

Integration role: this file is ABI/hardware-interface critical. The masks and shifts encode the hardware register contract for NBIO blocks, SR-IOV PF/VF routing, PCIe endpoint/downstream behavior, power management, interrupts, doorbells, and address remapping. Driver logic elsewhere likely uses these names with read-modify-write helpers, so correctness depends on exact bit positions.

Risks:

- A single incorrect mask or shift can silently program the wrong hardware field.
- Similar repeated groups for `F0`-`F7`, `VF0`-`VF7`, AID/XCC instances, and peer/LUT entries are easy to misuse by copy/paste.
- Some fields have masks narrower or wider than nearby peers; for example `AID0_XCC0_VF6/7` use `0x0001FFFFL` while most comparable base-address fields use `0x0000FFFFL`.
- Clear/status registers place status bits in low positions and clear bits in upper positions, so writing masks blindly can acknowledge or alter state unexpectedly.
- Register names containing `DIS`, `IGNORE`, `BYPASS`, or `OVERRIDE` often have inverted semantics and should be handled carefully in feature enablement code.

Study notes: treat this chunk as data, not behavior. The useful way to read it is by subsystem: SR-IOV base mapping, PCIe/AER/LTR/DPA, doorbell/interrupts, power gating/BACO, SMN/SDP/GMI flow control, and indexed MMIO/scratch windows. When tracing usage, search for the register prefix rather than individual field suffixes, because code usually combines address macros from another header with these `__SHIFT` and `__MASK` constants.
