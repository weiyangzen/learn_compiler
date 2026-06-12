# Chunk Research: chunk_e7bd283b5c02_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 24322-26734

## Scope

This chunk is a generated AMD DPCS 4.2.3 register field header segment for the CR1 DPCS system and lane blocks. It exports C preprocessor constants for register field bit shifts and masks. There are no C functions, structs, runtime branches, loops, or direct MMIO accesses in this slice; the API surface is the set of `#define` names used by AMDGPU display/link PHY register helpers.

The chunk begins inside `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`, after several shift macros for that register were defined in the prior chunk. It ends at the complete `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL_TX_PWRUP_TIME_4` definition, just before `TX_PWRUP_TIME_5` begins on the following lines.

## API Surface

The exported macro naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible register groups cover 233 comment-delimited registers. Major groups are:

- `DPCSSYS_CR1_SUP_DIG_*`: supervisor digital override, debug, ASIC input, PLL, clock/reset, RTUNE, and analog status/override field definitions.
- `DPCSSYS_CR1_SUP_ANA_*`: supervisor analog prescaler, RTUNE, bandgap, MPLLA/MPLLB, ATB, control, override, and reserved field definitions.
- `DPCSSYS_CR1_LANE0_*`: full lane 0 digital ASIC lane/TX/RX interfaces, TX power-control timing and DCC controls, RX status counters/match controls, digital-to-analog TX override outputs, analog TX controls, and lane-level reserved/ATB fields.
- `DPCSSYS_CR1_LANE1_*`: beginning of lane 1 digital ASIC lane/TX/RX override and ASIC input/output definitions, RX EQ/CDR inputs, OCLA controls, and TX power-control P-state plus timing fields through `TX_PWRUP_TIME_4`.

The chunk includes symmetric MPLLA/MPLLB definitions for enable, dividers, VCO frequency, calibration force, fractional-N and spread-spectrum controls, SSC peak/stepsize fragments, divided clocks, HDMI clocks, charge-pump settings, MPLL power-control override/status/timers/calibration, and spread type. It also includes symmetric lane 0/lane 1 TX override and P-state definitions, with lane 1 continuing beyond this chunk.

These shift/mask macros pair with register offsets in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, where the corresponding names use `ixDPCSSYS_CR1_*` offset macros rather than `reg*` names.

## Control Flow

There is no software control flow in this chunk. The implied hardware programming flow is:

1. Compose field values using the `__SHIFT` and `_MASK` macros.
2. Address the target DPCS CR1 indexed register via the corresponding `ixDPCSSYS_CR1_*` offset macro.
3. Write or read fields through the display/link PHY register access layer.

At a hardware-sequencing level, these fields support supervisor-level setup before per-lane operation: configure or override PLLs and reference clocks, manage bandgap/RTUNE calibration, program MPLL power-up timings and status handling, then configure lane-level TX/RX override paths, TX P-state behavior, DCC controls, and diagnostic/status counters.

## State Represented

Supervisor digital state includes level overrides (`RX_VREF_CTRL`, `TX_VBOOST_LVL`, VCO reference selection), debug selectors, MPLLA/MPLLB ASIC input controls, PLL multipliers, SSC peak/stepsize split fields, HDMI/divided clock selectors, PHY reset/reference clock/test controls, RTUNE request/acknowledge/calibration state, and analog override/status mirrors.

Supervisor analog state includes prescaler DCO range/fine tune, RTUNE loop controls, bandgap current/voltage/ready/enable controls, MPLLA/MPLLB analog miscellaneous settings, override controls, ATB selectors, charge-pump gains, loop filter/resistor/capacitor controls, DAC ranges, reserved control registers, and switch power-measure fields.

MPLL power-control state includes override bits for force enable/ready/lock/clock enable/reset behavior, status bits for power-up state and lock/calibration conditions, DAC max-range controls, timer lock and timeout values, stable-clock counters, calibration settings, DAC output/status, and SSC spread type for both MPLLA and MPLLB.

Lane 0 state includes lane/TX/RX override inputs and outputs, ASIC-facing lane/TX/RX controls, TX P-state controls for P0/P0S/P1/P2, TX power-up timing windows, DCC bank/DAC select/ack/address controls, TX clock alignment, LBERT controls, RX status match/mask/sample/counter controls, digital analog override outputs, TX EQ/termination/DCC overrides, TX analog override/power/ATB/DCC/termination/misc fields, and reserved analog fields.

Lane 1 state starts the same pattern as lane 0 but within this chunk only reaches through `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL_TX_PWRUP_TIME_4`. It additionally includes lane 1 RX override and ASIC input groups not present in the visible lane 0 section of this chunk, including RX EQ and RX CDR VCO inputs.

## Dependencies

This header is a low-level generated dependency for AMDGPU DPCS/display PHY code. It depends on the matching `dpcs_4_2_3_offset.h` file for register indices and on register access helpers elsewhere in the AMD display driver for actual reads, writes, polling, and indexed CR access.

Macro consumers depend on exact field spelling, shift values, and mask widths. The file also mirrors related DPCS versions such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_2_sh_mask.h`, so generator or backport changes need to preserve version-specific width formatting and field presence.

## Risks

- Hardware ABI sensitivity: an incorrect shift or mask silently targets the wrong hardware bitfield and can break PLL setup, reference clock control, RTUNE calibration, lane power sequencing, TX/RX enablement, or diagnostics.
- Boundary risk: the chunk starts mid-register, so `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT` cannot be fully understood from this slice alone.
- Repetition risk: MPLLA/MPLLB and lane 0/lane 1 definitions are highly repetitive. Manual edits are prone to wrong instance prefixes, copied field names, or mismatched masks.
- Width and packing risk: many fields are narrow or split across registers, including PLL multipliers, SSC peak/stepsize fragments, timing fields, calibration codes, DCC controls, EQ settings, and status counters. Callers must mask and range-check source values before packing.
- Sequencing risk: enable, override-enable, request/ack, ready, lock, reset, calibration, and status fields have hardware ordering requirements that are not documented by these macros.
- Access semantic risk: names containing `STAT`, `STATUS`, `ACK`, `CAL`, `REQ`, `READY`, or `OVRD_EN` suggest read-only, write-one, latch, or handshake behavior, but this generated header does not encode access type.
- Reserved-field risk: many registers expose `RESERVED_*` masks. Callers should avoid setting reserved bits unless hardware documentation or generated initialization tables explicitly require it.

## Unresolved Cross-Chunk References

- Lines before 24322 contain the beginning of `DPCSSYS_CR1_SUP_DIG_SUP_OVRD_OUT`, including `RTUNE_ACK`, `MPLLA_STATE`, and `MPLLB_STATE` shift macros.
- Lines after 26734 continue lane 1 TX power-control with `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL_TX_PWRUP_TIME_5` and later DCC/diagnostic/analog lane 1 groups.
- Register offsets and address block context are not present in this chunk and must be resolved from `dpcs_4_2_3_offset.h`.
- Reset values, legal enum meanings, voltage/timing units, polling requirements, and read/write side effects are not visible here; they require adjacent generated headers, AMD display driver users, or hardware documentation.
