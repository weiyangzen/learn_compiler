## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCN 3.2.0 display/PHY hardware. It defines `#define` constants for register field shifts and masks, mostly under `C20_PHY_CR2_*`, covering RX adaptation/control/status, analog RX overrides, TX/RX PCS/PMA/FW transfer interfaces, IRQ control, and lane/context configuration.

Important symbol patterns:
- Every field generally has a `__SHIFT` and `_MASK` macro, e.g. `C20_PHY_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_3__DFE_EN__SHIFT` and `..._MASK`.
- Masks are 16-bit register fields with `L` suffix constants such as `0x0F80L`, `0xFFFFL`, `0x8000L`.
- Visible functional groups include:
  - `LANEX_DIG_RX_ADPTCTL_*`: RX adaptation knobs/status for CTLE, VGA, ATT, DFE taps, SSM, slicer offsets, DCC offsets, reset and fast-settle flags.
  - `LANEX_DIG_RX_STAT_*`: pattern match/stat counters, sample counters, statistic clock/control, counter freeze/stop.
  - `LANEX_DIG_ANA_XF_RX_*`: analog RX control/power/VCO/calibration/AFE/slicer/IQ/termination/status fields.
  - `RAWLANEX_DIG_TX_*`: TX PCS/FW/PMA transfer, context config, IRQ status/clear/mask/enable, FSM and clock controls.
  - `RAWLANEX_DIG_RX_*`: RX PCS/FW transfer, adaptation/margining controls, IRQ status/clear/mask/enable, termination/adaptation status/FOM and CDR status.
- Many macros expose paired live and override-enable fields, such as `*_OVRD_VAL` plus `*_OVRD_EN`, indicating caller code can force hardware interface values instead of normal hardware/firmware control.

Dependencies are purely preprocessor-level: this chunk has no includes, functions, structs, or type dependencies visible. Its consumers are expected to combine these masks/shifts with register access helpers elsewhere. The header itself does not encode register addresses in this chunk, only bit positions and masks.

Integration role: this file is ABI/binary-tooling-relevant because these constants define the exact bit layout used when programming DCN/PHY registers. Driver code can use them to pack/unpack register fields, poll status bits, enable or clear IRQs, select rates/widths/context configs, and control PHY calibration/adaptation sequences.

Risks:
- Manual edits are high risk: an incorrect mask/shift can silently program the wrong hardware bit.
- Reserved fields are explicitly named and masked; consumers should avoid writing nonzero reserved bits unless the broader register programming sequence requires preserving read-modify-write values.
- Several single-bit IRQ clear/status registers share very similar names; confusing status, mask, enable, and clear macros could cause lost interrupts or stuck events.
- The chunk starts and ends mid-file; the final visible macro `C20_PHY_CR2_RAWLANEX_DIG_RX_CTL_PHSADJ_MAP__RESERVED_15_8__SHIF` is truncated, so this partial view cannot establish the complete definition.

Study notes:
- Treat this as hardware contract data, not business logic.
- Study by grouping macros by register prefix before reading individual bitfields.
- For field usage, search consumer code for the full register prefix, not only field names like `ACK` or `RESET`, which are repeated across many registers.
- The visible layout is consistently 16-bit, so verify caller code preserves width and uses the matching register address definitions from the companion address header.
