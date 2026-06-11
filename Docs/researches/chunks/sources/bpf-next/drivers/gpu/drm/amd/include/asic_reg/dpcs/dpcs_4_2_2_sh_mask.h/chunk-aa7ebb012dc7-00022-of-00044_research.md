## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD GPU hardware register bitfield header. It defines `#define` constants for register field shifts and masks, mostly 16-bit fields, for DPCS CR2 lane 2, CR2 lane 3, and raw common PHY/PLL control blocks. There are no functions, structs, includes, or executable logic visible.

Important symbol pattern:

- Every register block is introduced by a comment like `//DPCSSYS_CR2_LANE2_DIG_RX_CDR_CDR_CTL_0`.
- Fields use paired macros:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Masks use hex constants with `L` suffix, usually constrained to `0x0000FFFFL`.
- The visible chunk starts mid-definition and ends mid-definition, so it is only a partial view of the header.

Major visible areas:

- Lane 2 RX digital controls: VCO calibration/status, XAUI comma mask, LBERT controls/errors, CDR controls/status, DPLL frequency/bounds, adaptive equalization, DFE tap status, slicer levels, statistic counters, pattern match controls, MPHY RX PWM/termination.
- Lane 2 analog TX/RX overrides: TX power/clock/reset/serial/data-rate override fields, TX termination/equalization/DCC DAC controls, RX power/AFE/CDR/VCO/calibration/slicer/scope/signal-detect controls, analog status.
- Lane 3 ASIC interface and TX power controls: lane loopback, TX/RX override inputs/outputs, ASIC input/output mirrors, repeater/master-lane coordination, TX P-state definitions, power-up timing fields, DCC DAC access.
- Lane 3 statistic and analog TX sections: RX statistic counters and pattern match fields mirror lane 2; analog TX override/equalization/status/DCC/measurement fields mirror lane 2.
- Raw common controls: PHY functional reset, MPLLA/MPLLB override inputs, bandwidth override values, SSC controls, lane FSM extension bit, fractional-N override values, common HDMI/PWM/RTUNE-related control fields before the chunk cuts off.

Dependencies and integration role:

- This header is a low-level hardware ABI map. Driver code elsewhere can include it to compose register writes and decode register reads without hard-coding bit positions.
- It likely pairs with address-definition headers for the same DPCS block; this file only provides field masks and shifts, not register offsets.
- Consumers must combine these macros with register access helpers, for example by shifting values by `__SHIFT` and masking with `__MASK`.

Risks and maintenance notes:

- Values must match the ASIC register specification exactly; a one-bit error can misprogram PHY power, PLL, CDR, equalization, lane training, or diagnostics.
- The file is highly repetitive across lanes. Manual edits are risky; changes should come from the same generator/source tables that produced the header.
- Several names preserve hardware naming quirks or typos, such as `TRESH`, `ORVD`, `PTTRN`, `PRECHRGE`, and mixed lowercase analog names. These should not be “cleaned up” unless all consumers and generated sources change together.
- Reserved masks are explicitly defined. Driver code should avoid setting reserved bits unless required by hardware documentation.
- The chunk boundary is incomplete at both ends, so global header guards, includes, license, and full macro coverage are not visible here.

Study notes:

- Read macro names from left to right: subsystem/register path, then field name, then whether it is a shift or mask.
- Lane 2 and lane 3 definitions are mostly parallel; comparing them helps identify per-lane replicated register layout.
- For binary/tooling work, treat these constants as part of the hardware-facing contract rather than normal application constants. They describe register encoding, not software policy.
