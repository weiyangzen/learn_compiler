## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD DPCS 4.2.2 register field mask/shift header. It contains only preprocessor constants, mapping named hardware register fields to bit positions and masks for 16-bit register values. The chunk begins mid-definition, so syntax completeness cannot be judged from this partial view.

Important symbol families visible here:

- `DPCSSYS_CR0_RAWAONLANE2_*`, `...LANE3_*`, and `...LANEX_*`: per-lane raw always-on lane register field definitions. These cover RX/TX disable overrides, RX loss-of-signal masking, signal-detect filtering/calibration, RX adaptation values, DFE tap values, slicer control, MPLL/RCAL status, DCC calibration codes, lane transceiver mode, firmware config words, and fast-calibration flags.
- `DPCSSYS_CR0_SUPX_DIG_*`: supervisor digital control/status fields for reference clock override, MPLLA/MPLLB divisors, HDMI clock dividers, PLL override inputs, fractional-N PLL parameters, charge pump settings, ASIC input mirrors, power-control state, lock/timer fields, and spread-spectrum controls.
- `DPCSSYS_CR0_SUPX_ANA_*`: supervisor analog control fields for prescaler, RTUNE, bandgap, MPLLA/MPLLB analog controls, test/ATB measurement selection, PLL control registers, and reserved analog tuning fields.

Each register field normally has a `__SHIFT` macro and a matching `_MASK` macro, for example `...__MPLLA_MULTIPLIER__SHIFT` with `...__MPLLA_MULTIPLIER_MASK`. These are intended for read-modify-write helpers or register packing/unpacking code elsewhere. Several full-register data fields use `data`, `VAL`, `ADDR`, or `DATA` with `0x0000FFFFL`, indicating whole 16-bit payload registers.

Visible dependencies are minimal: this chunk has no includes, functions, structs, or type usage. Its practical dependency is on consumers that know the corresponding register addresses and use these masks consistently. Integration-wise, it is part of AMDGPU display/PHY low-level hardware programming, acting as the compile-time hardware register layout contract for this ASIC block.

Main risks are hardware-definition risks rather than algorithmic ones. A wrong shift or mask can silently program the wrong PHY/PLL bit, affecting link training, signal detect, calibration, clocking, or power sequencing. Reserved-bit masks are present throughout and should be preserved during read-modify-write operations. Repeated lane-specific blocks make copy/paste or generation drift possible; `LANE2`, `LANE3`, and `LANEX` definitions are structurally similar and should not be manually renamed unless checked against the hardware source. Field spellings such as `TRESH` and `fiter` appear in macro names and should be treated as stable generated API names.

Study notes: read this file as a register schema, not behavior. To understand usage, look for consumers of specific macros such as `FAST_FLAGS`, `RX_SIGDET_CAL`, `MPLL_PWR_CTL_STAT`, or `REFCLK_OVRD_IN`. Pairing these shift/mask definitions with the companion address header is necessary before reasoning about actual MMIO access order or runtime effects.
