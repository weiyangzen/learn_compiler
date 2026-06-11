## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines preprocessor constants for register field shifts and masks, mostly for C20 PHY CR2 lane RX/TX control, calibration, adaptation, power, status, override, and analog-interface registers. There is no executable logic here; the file’s role is to provide ABI-like symbolic names for packing and unpacking MMIO/register values in DRM AMDGPU display code.

Important symbols follow the consistent pattern:

- `REGISTER__FIELD__SHIFT`: bit offset for a field.
- `REGISTER__FIELD_MASK`: bit mask for that field.
- Most visible registers are 16-bit wide, with masks ending in `L`, e.g. `0xFFFFL`, `0x00FFL`, `0x8000L`.
- Reserved fields are explicitly named, such as `RESERVED_15_8`, preserving full register layout.
- Repeated banked groups exist for calibration/adaptation data:
  - `C20_PHY_CR2_RAWLANEAON3_DIG_RX_DCC_*_BANK_0..3`
  - `C20_PHY_CR2_RAWLANEAON3_DIG_RX_ADPT_*_BANK_0..1`
  - `C20_PHY_CR2_RAWLANEAON3_DIG_RX_CAL_DONE_BANK_*`
- TX-side groups include ASIC override/input/output, power-state control, power-up timing, DCC control/status, clock alignment, LBERT test pattern registers, FIFO control, and analog transfer/status registers.
- RX-side groups include ASIC override/input/output, signal detect, CDR/VCO calibration, equalizer override, power-state control, DPLL frequency bounds, and LBERT status.

Dependencies are implicit C preprocessor use by AMDGPU display driver code. Consumers likely combine these constants with register address headers and helper macros/functions elsewhere, but this chunk only exposes field metadata. No includes, types, functions, or structs are visible.

Integration role is hardware interface definition. These constants let driver code avoid raw magic numbers when configuring Display Core Next PHY lane behavior: DCC calibration, IQ/adaptation results, lane loopback, TX/RX power sequencing, PLL/CDR/VCO calibration, signal detection, equalization, and analog override/status paths.

Risks and caveats:

- The chunk begins mid-token (`fine ...`) and ends mid-definition, so this is not a complete file view.
- Because this is hardware contract data, incorrect masks/shifts can cause silent register corruption or unstable display/link behavior.
- Many override-enable fields sit adjacent to override-value fields; code using them must set both intentionally.
- Repeated banked definitions are mechanically similar, which makes copy/paste or generator errors hard to spot by review.
- One visible oddity is `RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN`, where the field name says `P0` inside a `P2` register group. This may be a source-generation naming artifact or typo, but should be verified against hardware docs before changing.

Study notes:

- Treat this header as generated register schema, not hand-authored business logic.
- Read names from right to left: register block, register, field, then shift/mask.
- For write paths, study paired fields like `*_OVRD_VAL` and `*_OVRD_EN`.
- For status polling, focus on fields such as `*_DONE`, `*_ACK`, `*_VALID`, `*_FSM_STATE`, `*_PWRSM_STATE`, and calibration result bits.
- For binary/ABI tooling, this file is relevant because the numeric masks and shifts define the bit-level interface between kernel driver and GPU display PHY hardware.
