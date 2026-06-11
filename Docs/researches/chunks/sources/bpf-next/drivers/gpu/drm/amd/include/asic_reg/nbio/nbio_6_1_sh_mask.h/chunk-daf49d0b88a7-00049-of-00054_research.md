## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU/NBIO register bitfield mask header. It defines C preprocessor constants for 16-bit hardware register fields in the `DWC_E12MP_PHY_X4_NS_X4_3` PHY block, mostly `__SHIFT` and `_MASK` pairs used by driver code to pack, extract, or update register fields.

Important visible symbol groups:

- `RAWCMN_DIG_MEM_CMN5_*` and `RAWCMN_DIG_MEM_CMN6_*`: repeated memory/register-bank entries such as `B2_R12` through `B7_R31` and `CMN6_B0_R0` through `CMN6_B6_R31`. Each exposes a single `DATA` field at shift `0x0` with mask `0xFFFFL`.
- `RAWCMN_DIG_CMN_CTL`: common control bits, notably `PHY_FUNC_RST`.
- `RAWCMN_DIG_MPLLA_*` / `MPLLB_*`: PLL bandwidth and spread-spectrum override fields, including override values, enable bits, SSC range, fractional control, clock select, and reserved masks.
- `RAWLANE0_DIG_*` and `RAWLANE1_DIG_*`: per-lane PCS/PMA/FSM/AON/IRQ definitions. Lane 0 and lane 1 have closely mirrored field layouts for TX/RX override, PCS input/output, adaptation, calibration, FSM status, tuning, and interrupt masks.
- `RAWLANE*_DIG_PCS_XF_TX_*` and `RX_*`: TX/RX request/reset/rate/width/power-state/adaptation handshakes between PCS and override logic.
- `RAWLANE*_DIG_FSM_*`: finite-state-machine override and status fields, including jump address, command start, override enable, state, command ready, ALU flags, wait-count flags, and fast calibration flags.
- `RAWLANE*_DIG_AON_*`: always-on analog/adaptation state, including IDAC/VDAC offsets, phase adjustment, PLL coarse tune, RTUNE values, RX adaptation values, and fast flag aggregation.
- `RAWLANE0_DIG_IRQ_CTL_*`: visible lane 0 interrupt request, clear, and mask bits for RX reset/request/rate/pstate/adaptation events.

Dependencies and integration role: this header has no functions or types in the visible chunk; it is consumed by C driver code through macro expansion. The naming convention implies pairing with address-definition headers and AMD register access helpers elsewhere. Callers are expected to combine masks and shifts manually or through local bitfield macros.

Risks:

- The file is highly repetitive and likely machine-generated; hand edits are risky because a single incorrect mask/shift silently corrupts hardware programming.
- Many fields are reserved but still given masks. Driver code should avoid writing arbitrary values into reserved bits unless the register programming sequence explicitly preserves existing values.
- Lane 0 and lane 1 definitions are nearly identical; copy/paste mistakes are easy when selecting lane-specific macros.
- All visible masks are suffixed with `L`; consumers should be aware of integer type width/sign behavior when these are used in wider register expressions.
- The chunk ends mid-token at `#defin`, so this is only a partial view and cannot confirm file completeness, include guards, or later lane definitions.

Study notes: read these definitions as a hardware ABI surface, not business logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; values should be shifted into position and masked before writes, and reads should be masked then shifted down. For this chunk, the main conceptual areas are common PHY memory/register banks, PLL override controls, per-lane PCS/PMA handshake controls, RX adaptation/calibration status, and IRQ mask/clear bits.
