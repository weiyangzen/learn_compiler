## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DPCS 4.2.0 register bitfield mask/shift header. It defines C preprocessor constants for extracting or composing hardware register fields, mainly 16-bit register layouts under `DPCSSYS_CR2_RAWCMN_*` and per-lane `DPCSSYS_CR2_RAWLANE{0,1,2}_*` namespaces.

Important visible symbol groups:

- `*_SHIFT` and `*_MASK` macros define bit positions and masks for each field.
- Common/AON controls include RTUNE values, SRAM boot/load config, power-gating overrides, supervisor overrides, VREF/resolution status, and reference range overrides.
- Lane PCS/PMA controls repeat across lanes 0 and 1, with lane 2 beginning near the chunk end.
- TX/RX PCS fields cover `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLL*`, reset/request handshakes, detect-RX, beacon, async, data enable, loopback, and equalization controls.
- FSM groups expose override controls, memory/status monitors, fast calibration/adaptation flags, calibration status, lock bits, DCC status, and OCLA/debug enables.
- IRQ groups define raw IRQ status, clear bits, and masks for RX/TX reset/request/rate/pstate/adaptation, lane mode, phase calibration, loopback, and DCC-on-demand events.
- ATE groups provide manufacturing/test override fields for TX/RX PCS behavior.

Dependencies are only C preprocessing consumers visible here: no includes, types, functions, or inline helpers appear in the chunk. The integration role is ABI-like hardware description for AMDGPU display/PHY code: other source files can use these constants with MMIO register read-modify-write helpers to set fields without hardcoding bit positions.

Risks and caveats:

- The chunk starts mid-definition and ends mid-definition, so file guards, includes, address definitions, and surrounding context are unavailable.
- Values appear tightly coupled to ASIC register specifications; manual edits are high risk.
- Reserved masks are explicitly defined and should generally be preserved/avoided by callers unless hardware docs say otherwise.
- Repeated lane blocks are nearly identical; copy/paste or generator drift could cause subtle lane-specific errors.
- All visible masks are `L`-suffixed integer constants, mostly within 16 bits; callers should still use appropriate unsigned/MMIO-width types to avoid sign or promotion surprises.

Study notes: read this as data, not logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; field values must be shifted into position and masked before writes, and reads need mask then shift. The lane sections show the PHY split between PCS-facing controls, PMA-facing controls, FSM/calibration state, IRQ plumbing, and ATE/test overrides.
