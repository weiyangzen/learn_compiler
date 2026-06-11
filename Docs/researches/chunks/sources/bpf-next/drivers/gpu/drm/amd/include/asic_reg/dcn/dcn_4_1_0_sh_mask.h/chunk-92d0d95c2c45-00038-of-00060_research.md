## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD DCN 4.1.0 display PHY/DPCSSYS hardware. It contains only preprocessor `#define`s, mapping hardware register fields to `__SHIFT` offsets and `MASK` constants. The visible portion covers late `DPCSSYS_CR1_LANE2`, much of `DPCSSYS_CR1_LANE3`, common raw PHY controls, AON/common tuning values, and the start of raw lane 0 PCS override definitions.

Important symbol families:
- `DPCSSYS_CR1_LANE2_*`: lane 2 RX statistic counters, analog TX/RX override/status, calibration, termination, EQ, DCC DAC, ATB measurement, RX clock/CDR/power/calibration fields.
- `DPCSSYS_CR1_LANE3_*`: lane 3 ASIC TX/RX override inputs/outputs, TX power-state tables, power-up timing, DCC DAC access, TX clock alignment, LBERT, RX statistic counters/match controls, analog TX override/status/DCC/ATB fields.
- `DPCSSYS_CR1_RAWCMN_*`: common PHY reset, MPLLA/MPLLB override and SSC controls, MPLL state control, SRAM init/status, OCLA, support analog override, firmware/PCS ID codes, RTUNE values, SRAM boot/load configuration, power-gating override, reference range, misc configuration.
- `DPCSSYS_CR1_RAWLANE0_*`: beginning of raw lane 0 PCS transfer TX override fields.

The dependency surface is purely C preprocessor-based. Consumers are expected to combine these macros with register read/modify/write helpers elsewhere in the AMD DRM/DC code, typically by masking and shifting values into 16-bit hardware fields. This file has no functions, types, includes, or runtime logic in the visible chunk.

Integration role: it is ABI/hardware-interface glue. The macro names encode register block, lane, register, field, and whether the value is a `SHIFT` or `MASK`. Driver code relies on these constants to program PHY state, lane power transitions, PLL/SSC behavior, calibration controls, analog overrides, and diagnostic/statistical counters without hard-coding bit positions.

Risks:
- Incorrect masks/shifts directly misprogram hardware; many fields control power, reset, PLLs, calibration, termination, and signal integrity.
- Reserved/NC fields are explicitly defined; callers should avoid writing them unless the hardware programming guide requires it.
- Repetitive lane definitions invite copy/paste mistakes across lane 2/lane 3, especially where fields are similar but not identical.
- Several fields are multi-register splits, such as timing/count values and TX EQ/leg pull controls; callers must assemble/disassemble them consistently.
- The chunk starts and ends mid-file, so guard macros, includes, and the full neighboring register address definitions are not visible here.

Study notes:
- Treat this as generated hardware metadata, not hand-written business logic.
- Pattern: field value extraction is generally `(reg & FIELD_MASK) >> FIELD_SHIFT`; insertion is generally `(value << FIELD_SHIFT) & FIELD_MASK`.
- Lane 3 largely mirrors lane 2 analog TX sections, but also includes visible ASIC override and TX power-control groups.
- `*_OVRD_EN` and `*_OVRD_VAL` pairs indicate manual override paths for hardware-controlled signals.
- `*_SELF_CLEAR_DISABLE`, `*_START`, `*_DONE`, `*_ACK`, and `*_REQ` fields indicate handshake or pulse-style control semantics that require careful sequencing in caller code.
