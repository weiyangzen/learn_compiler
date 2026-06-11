## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

Partial generated-style AMDGPU ASIC register bitfield header for NBIF 6.3.1. This chunk defines `#define` constants for register field shifts and masks, grouped by register comments and `addressBlock` comments. It contains no functions, types, or control flow; its role is to provide compile-time constants used by driver code to read, write, mask, and compose MMIO/SMN/PCIe register values.

Important symbol patterns:
- Every field appears as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Masks are 32-bit hex constants with `L` suffix, commonly full-width (`0xFFFFFFFFL`), byte/nibble fields, or single-bit flags.
- Repeated per-function/per-VF fields are encoded explicitly, e.g. `VF0` through `VF30`, PCIe functions `F0` through `F7`, virtual channels `VC0` through `VC7`, and scratch registers `0` through `15`.

Main register areas visible:
- PASID error handling: `BIF_PASID_ERR_CLR` clears per-function PASID errors for device 0 functions F0-F6.
- Virtual wire controls: `NBIF_VWIRE_CTRL`, `NBIF_SMN_VWR_*`, and `NBIF_SDP_VWR_*` configure SMN/SDP virtual-wire disable, reset override/default, trigger, write-trigger, and voltage-change behavior.
- Clock/power/perf controls: `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `BIFC_EARLY_WAKEUP_CNTL`, `NBIF_PERF_COM_COUNT_ENABLE`, `NBIF_BX_PERF_CNT_FSM`, and perf counter high-half registers define clock gating, deep sleep, early wake, and performance counter fields.
- SMN master controls: `SMN_MST_CNTL0`, `SMN_MST_EP_CNTL1`, and `SMN_MST_EP_CNTL2` configure arbitration, zero-byte-enable behavior, posted-mask enable, and multi-transaction-ID behavior.
- BIFC/SDP/GMI pool credits and arbitration: `BIFC_*_POOLCRED_ALLOC`, `BIFC_A2S_*`, and tag allocation registers expose virtual-channel credit allocation, weighted round-robin fields, chaining, reorder, bypass, and tag minimums.
- RAS block: `BIFL_RAS_CENTRAL_*`, `BIFL_RAS_LEAF{0..3}_{CTRL,STATUS}`, `BIFL_IOHUB_RAS_IH_CNTL`, and `BIFL_RAS_VWR_FROM_IOHUB` describe error event, poison, parity, timeout, interrupt, egress-stall, and MCA logging bits.
- PCIe RCC downstream/downport/endpoint blocks: `RCC_DWN_*`, `RCC_DWNP_*`, `RCC_EP_*`, and `RCC_DEV*` cover PCIe error reporting, AER timers, LTR, FLR, link speed straps, hidden config decode, bus control, requester IDs, DPA capability/substate power allocation, PME service, TPH, PASID error ignore controls, and margining parameters.
- BIF BX system/register aperture: `BIF_BX1_PCIE_INDEX/DATA`, BIOS/SBIOS/driver/FW scratch registers, MMIO CAM mapping, PF MM/RSMU indirect access, scratch, interrupt, BACO, ring buffer, mailbox, pad controls, save/restore, and S5 dummy/memory-power controls.
- SR-IOV/PF/VF controls: `BIF_BX1_VF_REGWR_EN`, `BIF_BX1_VF_DOORBELL_EN`, `BIF_BX1_VF_FB_EN`, corresponding status registers, and `BIF_BX_PF1_*` doorbell/GPA aperture and HDP flush controls.

Dependencies and integration:
- This header depends only on the C preprocessor and is intended to be included by AMDGPU low-level register access code alongside matching address headers.
- It likely pairs with register-offset definitions elsewhere; this file only provides bit positions and masks, not register addresses.
- Driver code will typically use these constants with read-modify-write helpers, e.g. masking a register value with `*_MASK` and shifting by `*_SHIFT`.

Risks:
- Because this is hardware ABI-like data, any incorrect mask or shift can silently program the wrong register bits.
- Several registers expose clear/status pairs where writing the wrong bit can clear diagnostics or alter interrupt state.
- SR-IOV, doorbell, FB, and register-write enable fields are security-sensitive: incorrect use can expose PF/VF access or break isolation.
- Power-management fields such as BACO, deep sleep, link down, LTR, and clock gating can cause hangs or resume failures if changed without matching hardware sequencing.
- This chunk starts mid-definition and ends mid-line at `BIF_BX_PF1_GPU_HDP_FLUSH_REQ__RSVD_ENG0__SHIFT`, so conclusions are limited to the visible portion.

Study notes:
- Treat this as generated register metadata, not hand-authored logic.
- When studying call sites, search for the register prefix, not only the full macro name; many call sites combine address macros from a paired header with these mask/shift macros.
- For bitfield correctness, verify that `(mask >> shift)` has the expected field width before using a value.
- Pay special attention to fields with side effects: `*_CLR`, `*_CLEAR`, `*_TRIG`, `*_ENABLE`, `*_DIS`, `*_STATUS`, ring-buffer pointers, BACO power bits, and interrupt controls.
