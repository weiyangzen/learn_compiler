## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a partial view of an AMD GPU DPCS 4.2.0 register bitfield mask header. It contains only preprocessor constants, mainly `#define` pairs for `__SHIFT` and `_MASK` values used to encode/decode 16-bit hardware register fields for DPCS lanes.

Important symbol families visible:

- `DPCSSYS_CR1_LANE0_*`: lane 0 digital/analog TX override, TX power control, DCC DAC, TX clock alignment, RX statistic/match/counter, and analog TX tuning/status fields.
- `DPCSSYS_CR1_LANE1_*`: lane 1 equivalents, with broader RX coverage visible: RX override inputs, RX equalization, CDR/VCO calibration, RX power states, RX adaptation control/status, RX stat counters, MPHY PWM/termination controls, and analog TX override/equalization fields.
- Naming convention is consistent:  
  `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the bit mask, commonly within `0x0000FFFFL`.
- Many registers are 16-bit-style fields despite C constants being long-suffixed hex literals.
- Repeated control/status patterns include override enable bits such as `*_OVRD_EN`, status/ack bits such as `ACK`, `VALID`, `DONE`, `CAL_DONE`, and reserved fields named `RESERVED_*` or `NC*`.

Dependencies are purely preprocessor-level. This file depends on consumers knowing the matching register address definitions elsewhere; this chunk only provides field layout metadata. It is likely included by AMD DRM display/PHY code that performs read-modify-write register programming through macros or helper APIs.

Integration role: this header forms the ABI-like contract between driver source and DPCS hardware register layouts. Driver code can combine these masks/shifts with register I/O helpers to set lane power states, TX/RX equalization, RX adaptation, CDR/VCO calibration, pattern/stat counters, loopback, MPHY PWM, and analog override controls without hardcoding bit positions inline.

Risks and caveats:

- The chunk begins and ends mid-file; the first visible line is truncated (`ine ...`) and the last visible line is cut at `#de`, so full header guards, includes, earlier lane 0 definitions, and later lane 1/other-lane definitions are not visible.
- A typo-like symbol appears in `SHIFT_MASTER_LANE_ORVD_EN`; consumers must use the generated spelling exactly.
- Reserved masks are exposed like normal fields. Writing reserved bits can be dangerous unless caller code masks them out intentionally.
- Lane 0 and lane 1 definitions are mostly parallel but not identical in visible scope; avoid assuming every field exists for every lane without checking the complete file.
- Multi-part fields exist, e.g. `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`; consumers must assemble/disassemble them carefully.

Study notes:

- Treat this as generated hardware description, not algorithmic code.
- Start by grouping by lane, then by subsystem: `DIG_ASIC_*`, `DIG_TX_PWRCTL_*`, `DIG_RX_PWRCTL_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, `DIG_RX_ADPTCTL_*`, `DIG_RX_STAT_*`, and `DIG_ANA_*`.
- For any field write, use both mask and shift together; do not infer widths from names alone.
- The visible constants suggest 16-bit register windows with several logical control planes: ASIC-facing signals, override paths, analog-facing outputs, calibration/status paths, and measurement/statistic counters.
