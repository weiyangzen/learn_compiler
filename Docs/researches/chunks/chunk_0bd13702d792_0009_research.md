# Chunk Research: chunk_0bd13702d792_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 19126-21543

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It contains preprocessor constants for 16-bit-oriented hardware register fields: `*_SHIFT` macros give field bit positions and `*_MASK` macros give raw masks, usually with an `L` suffix. There are no C functions, structs, enums, variables, includes, or executable statements in this range.

The requested range starts in the middle of `DPCSSYS_CR0_RAWAONLANE2_DIG_TXRX_OVRD_IN`, continues through the tail of lane 2, all visible lane 3 definitions, all visible generic `RAWAONLANEX` definitions, and then enters the shared `SUPX` supervisor/PLL/register-control area. It ends inside `DPCSSYS_CR0_SUPX_DIG_CLK_RST_REF_VPHUD`; the following `RTUNE` register blocks are outside this chunk.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU DPCS register access code. The visible macros follow the generated forms:

- `DPCSSYS_CR0_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR0_<BLOCK>_<REGISTER>__<FIELD>_MASK`

The chunk contains 316 register comment blocks and 2,102 `#define` lines: 1,052 shift definitions, 1,056 mask definitions, and a few boundary/other field definitions caused by arbitrary chunk boundaries. Major groups visible here:

- Tail of `RAWAONLANE2`: TX/RX disable override, RX loss-of-signal mask count, signal-detect filter and status, RX PMA override outputs, RX signal-detect thresholds/calibration code, VREFGEN enable, IOFF/ICONST/VREFGEN calibration code, RX DCC calibration ICM/IDF/QCM/QDF code registers for bank 0 and 1, TX DCC bank address/data/control, MPLL bandgap control, signal-detect output override/input, firmware/adaptation/calibration config words, lane transceiver mode override/input, RX signal-detect config, and TX DCC config.
- `RAWAONLANE3`: a full per-lane register set for lane 3. It starts with AFE attenuation/CTLE offsets and covers RX adaptation IQ/FOM, DFE summer/phase/data/bypass/error offsets, even/odd reference levels, phase-adjust linear/map values, MPLLA/MPLLB coarse tuning, initial power-up done, ATT/VGA/CTLE/DFE tap adaptation values, adaptation-done status, fast startup/calibration flags, slicer controls, common calibration MPLL/RCAL status, adaptation control words 0-7, MPLL disable, TX/RX disable overrides, LOS/signal-detect controls, RX PMA overrides, calibration code banks, TX DCC access, firmware config, lane mode, and signal-detect/TX-DCC config.
- `RAWAONLANEX`: a generic or broadcast-style lane register set mirroring the lane 3 per-lane layout and field names under the `LANEX` prefix. It provides the same AFE/RX adaptation/DFE/slicer/calibration/override/TX-DCC/firmware/lane-mode/signal-detect macro families for code that targets a lane-agnostic register block.
- `SUPX_DIG`: supervisor digital controls. This includes ID code words; reference clock override; MPLLA/MPLLB divider and HDMI clock override inputs; MPLLA/MPLLB override inputs 0-5; SSC peak and step-size words; charge-pump override and gear-shift override fields; common supervisor override/prescaler/level/debug fields; ASIC input readback fields for MPLLA/MPLLB, divider clocks, HDMI clocks, bandgap, charge pump, level, and general supervisor inputs.
- `SUPX_ANA`: analog supervisor and PLL controls. Visible blocks include prescaler and RTUNE control, bandgap controls, power-measurement switch, MPLLA/MPLLB miscellaneous controls, override controls, ATB measurement selectors, PLL control words, and reserved/test/bypass fields for both MPLL instances.
- `SUPX_DIG_MPLLA/MPLLB_MPLL_PWR_CTL`: digital MPLL power-control/status/timing fields for both MPLLA and MPLLB. These define override selection, feedback/pixel clock enables, fast power-up/lock controls, debug test bus selection, `DIV10_EN`, FSM state, lane select status, output/fb/pclk enable status, calibration/reset/analog-enable/lock status, DAC max range/input, lock/stable timers, gearshift/preset timers, PCLK stable enable/disable and power-down timers, calibration override, analog DAC output, and SSC spread type.
- `SUPX_DIG_CLK_RST_*`: beginning of clock/reset power-up timing controls for bandgap and reference domains, including bandgap supervisor enable, lane enable, kick-start timing/state-update enable, reference VREG fast-start timing, fast wait flags, and the start of reference VPHUD selection/enable.

## Control Flow

There is no local control flow. These macros are compile-time constants only.

Expected consuming flow outside this chunk is:

1. Pick a DPCS register address from the matching generated address header.
2. Use the matching `SHIFT` and `MASK` constants with AMDGPU/DC register helpers for field packing, read/modify/write updates, or readback decoding.
3. For lane blocks, code programs or reads receiver adaptation, DFE, signal detect, DCC, PMA override, lane mode, and calibration state for a concrete lane instance or generic lane selector.
4. For `SUPX` blocks, code programs or reads shared reference clock, PLL, bandgap, prescaler, RTUNE, SSC, charge pump, and MPLL power sequencing state.

This header does not encode legal enum values, register addresses, reset values, access permissions, polling loops, write-one-to-clear behavior, or required hardware sequencing.

## State And Data Effects

This chunk has no storage and changes no software or hardware state by itself. Its constants describe stateful hardware fields that consumers may use to drive DPCS PHY behavior:

- Per-lane RX adaptation and DFE fields describe equalization/calibration values, adaptation completion, and fast-calibration bypass or acceleration flags.
- PMA, signal-detect, LOS, VREFGEN, termination, slicer, and TX/RX disable override fields can force or observe physical receiver/transmitter behavior.
- RX and TX DCC calibration fields expose or program calibration code banks and TX DCC banked address/data access.
- MPLLA/MPLLB lane coarse tune, disable, common-calibration status, and supervisor PLL controls influence clock generation and lane PLL availability.
- Supervisor digital and analog fields describe clock-source overrides, HDMI/divider clock controls, SSC parameters, charge-pump parameters, bandgap/reference power-up timing, RTUNE/prescaler controls, ATB/test measurement selection, and MPLL power-state/status/timing.

Incorrect masks or shifts would not produce compiler errors but can corrupt adjacent hardware fields during read/modify/write operations. Likely symptoms include failed link bring-up, bad receiver adaptation, wrong lane mode, disabled TX/RX paths, unstable signal-detect behavior, broken DCC/RTUNE calibration, incorrect PLL frequency/lock behavior, or unsafe analog override settings.

## Dependencies

- The direct language dependency is the C preprocessor; the file contributes globally visible macros after inclusion.
- These field macros depend on companion DPCS 4.2.2 register address definitions, normally generated in the matching `dpcs_4_2_2_d.h`-style header. This slice does not define MMIO offsets.
- Consumers depend on AMDGPU Display Core/DPCS register helper conventions that pair `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` with address macros and generated register tables.
- Semantic correctness depends on AMD DPCS 4.2.2 hardware metadata. This chunk records bit layout only, not field meanings beyond names, reset defaults, legal values, side effects, access types, or sequencing constraints.
- The repeated lane instances are an important generated contract: lane 3 and `LANEX` mirror earlier lane layouts, and shared code may rely on the same field names under different register prefixes.
- MPLLA and MPLLB supervisor blocks are paired and mostly symmetric. Code that parameterizes over PLL instance depends on these names and field layouts staying aligned.

## Risks And Invariants

- The range is not self-contained. It begins after the first `RAWAONLANE2_DIG_TXRX_OVRD_IN` shift (`RX_DISABLE_OVRD_VAL__SHIFT`) and after that register's comment. It ends after `SUPX_DIG_CLK_RST_REF_VPHUD` masks, just before `SUPX_DIG_RTUNE_DEBUG`.
- Bitfield integrity is the core invariant. Every `*_MASK` must match its corresponding `*_SHIFT` and field width; many registers pack multiple adjacent fields into a 16-bit value, so an incorrect mask can silently alter neighboring hardware controls.
- Reserved masks are part of the generated register shape. Consumers should generally preserve reserved bits through read/modify/write unless the hardware programming guide says otherwise.
- The `L` suffix and hexadecimal mask widths should be preserved. Some masks use full 16-bit ranges such as `0x0000FFFFL`; changing signedness or width assumptions can affect macro arithmetic in register helpers.
- Some field names are generated with inconsistent casing or spelling, such as `data`, `sup_*`, `ctr_*`, `TRESH`, and `tunning`. These names are API, despite spelling issues; hand-normalizing them would break consumers.
- Override fields commonly appear as value/enable pairs. Programming a value bit without the corresponding override-enable bit, or using a lane-specific macro with a shared/broadcast address, can create hard-to-debug hardware behavior.
- `RAWAONLANEX` appears to be a generic lane form, not a simple duplicate of lane 3. Its relationship to concrete lane addressing must be resolved through address headers and call sites.
- Analog supervisor and MPLL control fields are high risk because they can affect PLL lock, calibration, power sequencing, reference generation, or test paths. The header gives no safety rails around legal values.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR0_RAWAONLANE2_DIG_TXRX_OVRD_IN`, including its comment and `RX_DISABLE_OVRD_VAL__SHIFT`, is before line 19126.
- Earlier `RAWAONLANE2` AFE/adaptation/DFE/fast-flag context is outside this chunk.
- `SUPX_DIG_RTUNE_DEBUG`, `SUPX_DIG_RTUNE_CONFIG`, and later RTUNE status/set-value blocks begin after line 21543.
- The include guard, file license, and any top-of-file generation metadata are outside this range.
- Matching register address macros are outside this slice, so this report cannot map these fields to offsets or determine whether `LANEX` is broadcast, indirect, or another concrete instance.
- Runtime use sites in AMDGPU/DC DPCS code are outside this chunk; they are needed to determine which fields are actively programmed, which are read-only status, and what sequencing is required.
- Hardware metadata is outside this chunk; valid enum values, reset defaults, access permissions, side effects, and silicon validation expectations remain unresolved.
