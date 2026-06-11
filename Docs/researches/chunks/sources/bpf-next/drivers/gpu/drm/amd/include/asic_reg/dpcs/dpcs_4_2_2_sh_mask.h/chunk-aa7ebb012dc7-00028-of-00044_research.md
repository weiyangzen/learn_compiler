## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD DPCS 4.2.2 register bitfield header for the DRM AMDGPU driver. It provides preprocessor constants for register field shifts and masks, mostly for 16-bit PHY/DPCS control/status registers. The visible region covers CR3 supervisor PLL/control blocks, analog control blocks, RTUNE/debug status, and lane 0 through the beginning of lane 1 TX/RX override and status fields.

Important symbols are all `#define` macros following the pattern:

- `DPCSSYS_CR3_*__FIELD__SHIFT`
- `DPCSSYS_CR3_*__FIELD_MASK`

The chunk heavily defines paired MPLL A/B fields: override inputs, ASIC inputs, SSC peak/stepsize, fractional-N quotient/remainder/denominator, charge pump settings, power-control FSM status, timer values, calibration override, DAC range/output, spread type, HDMI/div clocks, PMIX, and analog override outputs. Lane-specific definitions begin at `DPCSSYS_CR3_LANE0_*` and repeat for `LANE1_*`, covering TX/RX ASIC override inputs/outputs, TX p-states, TX power-up timing, DCC DAC controls, clock alignment, LBERT, RX statistic counters/match controls, analog TX EQ/termination/DCC controls, and analog status.

Dependencies are implicit: this file depends only on the C preprocessor and is intended to be included by AMDGPU register-access code that knows the corresponding register addresses from companion headers. No functions, structs, includes, or compile-time logic are visible in this chunk. Consumers are expected to combine these masks/shifts with register read-modify-write helpers elsewhere.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. The macro values encode exact hardware bit layouts, so driver code can write fields without magic numbers. It likely pairs with register offset headers for the same DPCS block and ASIC generation. The `DPCSSYS_CR3_LANE0_*`/`LANE1_*` repetition suggests per-lane PHY programming paths reuse the same field layout with lane-indexed register names.

Risks: correctness depends entirely on the numeric constants matching the hardware spec. A one-bit mask or shift error can misprogram clocks, PLL power, lane reset, calibration, or analog TX/RX behavior. Many fields are named `RESERVED`, `NC`, or override-enable bits; writing these accidentally may have undefined hardware effects. Several functional domains are interdependent, especially MPLL enable/reset/calibration, TX p-state timing, RTUNE, and DCC/termination controls, so consumers must preserve unrelated bits during updates.

Study notes: treat this file as a register map, not logic. Read it by grouping prefixes: `SUP_DIG_MPLLA/B` for supervisor digital PLL control, `SUP_ANA_*` for supervisor analog controls, `LANE0/1_DIG_ASIC_*` for lane digital interface override/status, `LANE0_DIG_TX_PWRCTL_*` for TX power sequencing, and `LANE0_ANA_TX_*` for analog TX tuning. The chunk starts mid-definition and ends mid-`LANE1_DIG_ASIC_RX_OVRD_IN_0`, so do not assume full register coverage from this excerpt alone.
