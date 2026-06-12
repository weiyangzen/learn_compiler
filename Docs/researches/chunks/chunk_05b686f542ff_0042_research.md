# Chunk Research: chunk_05b686f542ff_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 101342-103731

## Scope

This chunk is a generated, data-only slice of the NBIO 6.1 shift/mask header. It defines C preprocessor constants for 16-bit fields in the DesignWare E12MP PHY X4 namespace, specifically the `DWC_E12MP_PHY_X4_NS_X4_2_*` instance.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_2_SUPX_DIG_MPLLA_MPLL_PWR_CTL_MPLL_FBCLK_EN_AND_MPLL_FBDIGCLK_DIS_TIME_THRESHOLD`: only the final two mask macros for `MPLL_FBDIGCLK_DIS_TIME_THRESHOLD` and `RESERVED_15_8` are visible here. It then covers the rest of the supervisor/common `SUPX` MPLL/SSC/analog/RTUNE field definitions, a large generic-lane `LANEX` field surface for ASIC, TX/RX power, VCO calibration, CDR/DPLL, RX adaptation, statistics, digital analog bridge, analog TX, and analog RX controls, and the start of wildcard common-memory `RAWCMNX_DIG_MEM_CMN2` table field definitions. The range ends inside `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN2_B2_R2`, after its `DATA__SHIFT` macro but before its `DATA_MASK` macro.

There are no functions, structs, enums, typedefs, includes, inline helpers, storage definitions, or executable statements in this range. The visible API is entirely generated `#define` constants with the usual forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This line range contains 2,390 lines total, with 2,119 `#define` lines and 271 register comment markers.

## APIs And Data Defined

The public compile-time API consists of bitfield location constants. `__SHIFT` macros define the starting bit position of a field. `_MASK` macros define the bit mask for that field, almost always as a 16-bit hexadecimal literal with an `L` suffix.

Major visible macro families:

- `SUPX_DIG_MPLLA_*`: the tail of MPLLA feedback-clock/FBDIGCLK timing fields, then complete visible definitions for MPLL coarse tune, skip-calibration coarse tune, and SSC phase/frequency registers. Fields include `MPLL_COARSE_TUNE_VAL`, `MPLL_SKIPCAL_COARSE_TUNE`, SSC `DTHR`, `VAL`, `ZERO_FREQ`, `FRACN_CTRL_DIV`, `FREQ_CNT_INIT`, `FREQ_PK`, and frequency override bits.
- `SUPX_DIG_MPLLB_*`: MPLLB calibration, override, status, timing-threshold, coarse-tune, skip-calibration, and SSC fields. Control/status names include `LOAD_CNT`, `MPLL_SKIPCAL`, `MPLL_EXTCAL`, `EXT_CHKFRQ_EN`, `EXT_COARSE_TUNE`, `EXT_CAL_DONE`, `OVRD_SEL`, `MPLL_FBDIGCLK_EN`, `MPLL_PCLK_EN`, `FAST_MPLL_PWRUP`, `FAST_MPLL_LOCK`, `DTB_SEL`, `FSM_STATE`, `MPLL_TOOSLOW`, `CHKFRQ_DONE`, `MPLL_CAL_RDY`, lane select/status bits, clock enable bits, calibration/reset/analog-enable bits, and timing thresholds for VCO stabilization, PCLK enable/disable, VCO power-down, analog power-up, FBCLK enable, and FBDIGCLK disable.
- `SUPX_ANA_MPLLA_*` and `SUPX_ANA_MPLLB_*`: analog MPLL miscellaneous, override, and ATB fields for both PLLs. These expose override-enable/value pairs for analog enable, calibration, feedback clock, reset, ATB measurement selections, scope controls, comparator controls, charge-pump ATB controls, and reserved ranges.
- `SUPX_ANA_RTUNE_*`, `SUPX_ANA_SWITCH_*`, `SUPX_ANA_BG`, and `SUPX_DIG_RTUNE_*`: common RTUNE, switch measurement, bandgap, digital RTUNE configuration/status/set-value fields. Names include calibration compare outputs, calibration-start controls, reference or measurement selections, impedance-setting values, `DONE`, `TOOLOW`, and `TOOHIGH` status bits.
- `LANEX_DIG_ASIC_*`: generic lane ASIC override/input/output fields for lane-level, TX, RX, RX equalization, and RX CDR/VCO interfaces. These contain many `*_OVRD_VAL` and `*_OVRD_EN` pairs for resets, requests, P-states, low-power detect, rate, width, TX main/pre/post cursor, TX enable, RX adaptation, RX termination, CDR/VCO, and detected/status outputs.
- `LANEX_DIG_TX_PWRCTL_*` and `LANEX_DIG_RX_PWRCTL_*`: TX/RX power-state recipe fields for P0, P0S, P1, and P2, plus TX/RX power-up timing and RX power-up control fields. These define PLL selection, MPLL enable, TX/RX power state, reset behaviors, request timing, VCO wait or data-enable timing, lane-detection, calibration enable, and related reserved fields.
- `LANEX_DIG_TX_LBERT_*` and `LANEX_DIG_RX_LBERT_*`: loopback/BERT fields for mode selection, enable, sync/status, and error counting.
- `LANEX_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields, including tune value, calibration enable/reset, fine/coarse modes, done/status bits, FSM state, calibration counter/final values, and VCO correctness indicators.
- `LANEX_DIG_RX_CDR_*` and `LANEX_DIG_RX_DPLL_*`: RX alignment mask, CDR controls, SSC counters/gains, CDR status, DPLL frequency value, and DPLL frequency bounds.
- `LANEX_DIG_RX_ADPTCTL_*`: RX adaptation-control configuration fields `ADPT_CFG_0` through `ADPT_CFG_9`, reset adaptation configuration, adaptation status fields for ATT/VGA/CTLE/DFE taps, even/odd VDAC offset controls, slicer controls, bypass/error-slicer levels, statistics load/match/control/sample/count registers, and calibration-compensation clock control.
- `LANEX_DIG_ANA_*`: digital-to-analog bridge output fields for TX override, TX termination code, TX EQ override, RX control override, RX power override, RX VCO override, RX calibration, DAC controls, RX AFE ATT/VGA/CTLE, RX scope, slicer control, IQ phase/sense controls, calibration DAC control, analog signal-change enables, phase-adjust clock controls, and analog status.
- `LANEX_ANA_TX_*` and `LANEX_ANA_RX_*`: direct analog TX/RX field definitions for override measurement, TX power override, alternate bus, ATB selections, VBOOST, termination codes, IBOOST, override clock, miscellaneous TX controls, RX IQ skew ATB, DCC override, RX power controls, ATB reference, CDR AFE, miscellaneous override, calibration muxes, measurement controls, RX termination, slicer control, and RX ATB voltage-regulator fields.
- `RAWCMNX_DIG_MEM_CMN2_B*_R*`: beginning of wildcard/common memory table entries. Each visible table register has a single `DATA` field at shift `0x0` with an expected full-width mask `0xFFFFL`. In this chunk the visible sequence starts at `B0_R0`, includes all `B0_R0` through `B0_R31`, all `B1_R0` through `B1_R31`, and starts `B2_R0` through the `DATA__SHIFT` macro for `B2_R2`.

## Control Flow

There is no runtime control flow in this chunk. It has no branches, loops, calls, returns, polling, locking, or error paths.

The indirect consuming flow is the normal AMDGPU generated-register pattern:

1. Driver or generated table code includes `nbio_6_1_sh_mask.h` together with matching NBIO 6.1 offset/address/default headers.
2. A register helper, direct macro reference, or token-pasting pattern selects a register field.
3. For writes, the caller shifts a value by `__SHIFT`, constrains it with `_MASK`, and merges it into a register image for MMIO, SMN, or indirect PHY access implemented elsewhere.
4. For reads, the caller masks raw register bits and shifts them back into a symbolic field value.

This chunk therefore controls bit placement for hardware register access, but it does not itself access hardware or decide sequencing.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. Its constants describe hardware-visible state fields for the `X4_2` PCIe/NBIO PHY instance.

State represented by the macros includes:

- Supervisor/common PLL state: MPLLA/MPLLB calibration controls, coarse-tune values, SSC phase/frequency controls, PCLK/FBCLK/FBDIGCLK timing thresholds, reset/analog enable/status bits, and PLL FSM/status indicators.
- Supervisor analog state: MPLL analog override controls, ATB measurement selections, RTUNE calibration values/status, switch measurement state, and bandgap control/status.
- Generic lane ASIC state: lane/TX/RX request, rate, pstate, reset, width, low-power detect, enable, adaptation, equalization, CDR/VCO, and status/acknowledgement fields.
- TX/RX power-management state: P0/P0S/P1/P2 recipes, PLL selection, MPLL enable, power-up/down timing, reset timing, lane-detect behavior, and calibration triggers.
- RX signal-processing state: VCO calibration, CDR, DPLL, RX adaptation configuration, ATT/VGA/CTLE/DFE tap status, VDAC offsets, slicer levels, and RX statistics controls/counters.
- Diagnostic/test state: LBERT controls and error count, analog test-bus selections, scope/measurement controls, ATB voltage-regulator controls, and analog status mirrors.
- Common memory table state: `RAWCMNX_DIG_MEM_CMN2` data entries exposed as 16-bit `DATA` fields.

Incorrect definitions here do not mutate software state directly, but they can cause consumers to program or read the wrong hardware bitfield while still compiling cleanly.

## Dependencies

- The header-level include guard, license, and earlier definitions are outside this range. This chunk assumes the surrounding generated header context.
- These field definitions are meaningful only with matching generated address/default headers, especially `nbio_6_1_offset.h`, `nbio_6_1_default.h`, and `nbio_6_1_smn.h`.
- Consumers depend on the exact generated naming convention: full register path, double-underscore field separator, `__SHIFT` suffix for shifts, and `_MASK` suffix for masks.
- The `DWC_E12MP_PHY_X4_NS_X4_2_*` prefix ties this chunk to PHY X4 instance `2`; analogous chunks for `X4_0`, `X4_1`, and later/nearby `X4_2` ranges are needed for cross-instance consistency.
- Field legality, reset values, side effects of writes, reserved-bit requirements, and required register access ordering are not present in this chunk. Those semantics must come from the AMD register database, hardware programming guides, or the consuming AMDGPU/NBIO code.
- Runtime access paths are external. This file gives bit positions and masks, not MMIO/SMN addresses, indirect indexing rules, locking, delays, or polling behavior.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong shift or mask can silently redirect register writes into adjacent PHY fields.
- Every non-reserved field's mask must align with its shift and width. Consumers generally trust these generated pairs without independent validation.
- `RESERVED_*` fields are explicitly exposed. Code should avoid writing arbitrary values through reserved masks unless a hardware guide or generated sequence requires it.
- Override registers are high risk because many fields are paired `*_OVRD_VAL` and `*_OVRD_EN`; setting the enable bit changes whether normal ASIC/PCS/PMA control or a forced software value drives the PHY.
- Status, clear, mask, and control names can be visually similar in adjacent blocks. Mixing status-like fields with control/override fields can break link training, lose diagnostic information, or leave interrupts/statistics disabled.
- Power, PLL, VCO, CDR, DPLL, and adaptation timing fields affect link bring-up and stability. Bad constants may appear only as PCIe training instability or device bring-up failures.
- Repeated suffixes across MPLLA/MPLLB, TX/RX, P0/P0S/P1/P2, digital/analog, and ASIC/override/status namespaces are intentional. Any tooling must compare the full macro prefix, not only the final field name.
- `RAWCMNX_DIG_MEM_CMN2` is a dense generated table. Missing, reordered, or duplicate `B<n>_R<n>` entries can be hard to detect if handwritten consumers reference only selected entries.
- The line range is not register-group aligned at either boundary, so local completeness checks must explicitly account for partial first and last registers.

## Unresolved Cross-Chunk References

- Lines before 101342 contain the comment and first four macros for `DWC_E12MP_PHY_X4_NS_X4_2_SUPX_DIG_MPLLA_MPLL_PWR_CTL_MPLL_FBCLK_EN_AND_MPLL_FBDIGCLK_DIS_TIME_THRESHOLD`, including the shifts for `MPLL_FBCLK_EN_TIME_THRESHOLD`, `MPLL_FBDIGCLK_DIS_TIME_THRESHOLD`, `RESERVED_15_8`, and the `MPLL_FBCLK_EN_TIME_THRESHOLD_MASK` macro.
- Lines before this chunk also contain earlier `X4_2_SUPX` MPLLA power-control groups, so the visible MPLLA portion here is not the complete MPLLA register surface.
- Lines after 103731 contain `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN2_B2_R2__DATA_MASK` and the continuation of `RAWCMNX_DIG_MEM_CMN2` through later banks/rows. This chunk alone cannot verify the full `CMN2` table.
- Adjacent chunks are needed to determine where the `X4_2` instance begins and ends, and to compare this `LANEX` wildcard surface against concrete lane-specific `LANE0`-`LANE3` or `RAWLANE*` definitions.
- Actual users of these macros are outside this chunk. The order of hardware programming, required delays, access method, and ASIC-specific workaround context cannot be inferred from these generated defines alone.
