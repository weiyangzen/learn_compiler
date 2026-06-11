## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style C header fragment containing register bitfield shift and mask macros for AMD NBIO 6.1 ASIC register programming. It has no functions, types, includes, or executable logic visible; its purpose is to provide symbolic constants for packing, unpacking, and masking 16-bit hardware register fields.

Important visible symbol families:

- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMN_DIG_MEM_CMN*_B*_R*__DATA__SHIFT/MASK`: large repeated common-memory register fields. All visible `DATA` fields use shift `0x0` and mask `0xFFFFL`, indicating full 16-bit register payloads.
- `RAWCMN_DIG_CMN_CTL`: common PHY control, including `PHY_FUNC_RST` bit `0x0001L` and reserved upper bits.
- `RAWCMN_DIG_MPLLA_*` and `RAWCMN_DIG_MPLLB_*`: PLL bandwidth and spread-spectrum-clocking override controls, with enable bits such as `*_BW_OVRD_EN`, `*_SSC_CTL_OVRD_EN`, and `*_SSC_EN_OVRD_EN`.
- `RAWLANE0_DIG_*` / `RAWLANE1_DIG_*`: per-lane register masks for lane 0 and lane 1. The visible lane families include PCS TX/RX override inputs, PCS inputs/outputs, PMA handshake/override fields, FSM status/fast-mode controls, AON calibration/adaptation registers, IRQ status/clear/mask registers, and TX/RX control registers.
- RX adaptation/equalization fields include `ADAPT_AFE_EN`, `ADAPT_DFE_EN`, `ADAPT_REQ`, `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `EQ_ATT_LVL`, `EQ_VGA*_GAIN`, `EQ_CTLE_*`, and `DFE_TAP*` values.
- Handshake/status fields are mostly single-bit masks: `ACK`, `REQ`, `RESET`, `*_DONE`, `*_INIT`, `*_IRQ`, and `*_IRQ_CLR`.

Dependencies are purely preprocessor-level in this visible chunk. Consumers must combine these masks and shifts with register read/write helpers defined elsewhere; no such helpers are present here. The `L` suffix on masks makes the constants long integer literals, which matters for C integer promotion and bitwise operations.

Integration role: this file is an ABI-like hardware description surface for the AMD DRM driver. Correctness depends on these constants matching the ASIC register specification exactly. Driver code can use these macros to avoid hard-coded bit positions when programming NBIO PHY, PLL, lane, calibration, interrupt, and PCS/PMA state-machine registers.

Risks:

- The file is highly repetitive and likely generated; manual edits are error-prone.
- Many fields are named `RESERVED_*`; writing nonzero values through broad masks could affect undefined hardware behavior.
- Lane 0 and lane 1 definitions are structurally duplicated. A copy/paste or generation mismatch between lanes would be subtle.
- The chunk begins and ends mid-file, so include guards, surrounding register address definitions, and adjacent lane/register definitions are not visible.
- Full-width `0xFFFFL` data masks expose entire 16-bit registers; callers must know whether the register is safe to overwrite.

Study notes: read these macros as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. To set a field, mask the value to field width, shift by `__SHIFT`, and apply `__MASK` during read-modify-write. The visible register groups progress from common PHY memory and PLL controls into lane-specific PCS/PMA/FSM/AON/IRQ/TX/RX controls, which suggests this header is intended as a low-level map for PHY bring-up, reset, calibration, adaptation, and link-state management.
