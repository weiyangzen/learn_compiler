## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield mask/shift header. The visible section defines C preprocessor constants for 16-bit control/status registers under `C20_PHY_CR3_RAWLANE2`, `C20_PHY_CR3_RAWLANE3`, and `C20_PHY_CR3_RAWLANEAON0`, mainly for PHY lane digital TX/RX PCS/PMA, firmware handshakes, IRQ control, calibration, margining, adaptation, and FSM/debug state.

Important symbols are all `#define` pairs following the pattern:

- `REGISTER__FIELD__SHIFT`: bit offset for a register field.
- `REGISTER__FIELD_MASK`: bit mask, mostly `0x....L`.
- Many registers reserve unused upper bits as `RESERVED_...` masks, indicating 16-bit register layout.
- TX PCS/FW/PMA fields include `RESET`, `REQ`, `ACK`, `PSTATE`, `LPD`, `RATE`, `WIDTH`, `MPLL_EN`, `MPLLA/MPLLB`, loopback, deskew, recalibration, DCC, and termination controls.
- RX PCS/FW/PMA fields include `RESET`, `REQ`, `ACK`, `RX_VALID`, `ADAPT_REQ`, `ADAPT_FOM`, `MARGIN_IQ`, `MARGIN_VDAC`, `DFE_BYPASS`, `CDR_SSC_EN`, `CDR_VCO_CONFIG`, signal detect, equalizer, VCO, and PPM drift fields.
- IRQ definitions cover masks, enables, status, and clear bits for TX/RX rate, reset, request, loopback, RTUNE, term control, adaptation, and RX margining lifecycle events.
- FSM definitions expose override/jump controls, breakpoint registers, scratch registers, lock flags, status monitor fields, and many `FAST_*` / `SKIP_*` calibration controls.
- `RAWLANEAON0` registers appear to hold always-on or firmware-retained calibration state: SRAM recovery controls, startup/continuous algorithm skip flags, fast flags, MPLLA/MPLLB DCC bank values, calibration done flags, RX VDAC/IDAC offsets, DFE offsets, IQ calibration, and DCC bank values.

Dependencies are purely preprocessor-level: this header provides numeric constants to C code elsewhere. No functions, types, includes, conditionals, or executable logic are visible in the chunk. It likely integrates with AMDGPU/DC register access helpers that compose register values by shifting field values and applying masks, but no such users are present in the provided text.

Integration role: the file is ABI/hardware-interface relevant. These constants encode the hardware register bit layout for DCN 3.2 PHY programming. Driver code using these masks must match the silicon register specification exactly, especially for calibration sequencing, firmware handshakes, IRQ acknowledgements, and power/link-state transitions.

Risks:

- The chunk starts mid-definition and ends truncated, so file-level guards, includes, and adjacent complete definitions are not visible.
- Constants are highly repetitive and probably generated; manual edits risk silent hardware misprogramming.
- Several fields have paired value and override-enable bits; setting a value without the corresponding `*_OVRD_EN` bit may have no effect, while setting override bits incorrectly could bypass normal firmware/PHY control.
- Reserved masks dominate many registers; callers should preserve reserved bits when doing read-modify-write.
- IRQ status and clear registers use similar names but distinct fields; confusing `*_IRQ` and `*_IRQ_CLR` could leave interrupts stuck or clear events prematurely.
- Calibration skip/fast flags can materially alter PHY bring-up behavior; use only with clear sequencing knowledge.

Study notes:

- Treat each `//REGISTER_NAME` comment as the start of one register’s field map.
- Learn the naming hierarchy: `C20_PHY_CR3` → raw lane or always-on block → `DIG_TX`/`DIG_RX`/`DIG_FSM` → interface/control group → register.
- For each field, derive width from mask rather than from shift alone.
- Repeated banked definitions (`BANK_0` through `BANK_3`) indicate per-bank calibration storage for recalibration or rate-dependent settings.
- Handshake groups commonly follow `IN`, `OUT`, `OVRD_IN`, and `OVRD_OUT` naming; compare them before using a field because direction and override semantics differ.
