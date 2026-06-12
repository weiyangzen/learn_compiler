# Chunk Research: chunk_fb0ce19e198a_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 115072-117515

## Scope

This chunk is a generated AMD DCN 3.2.0 ASIC register bitfield header slice. It contains only preprocessor constants: `#define` entries for register field shifts and masks, grouped by `//<register_name>` comments. There are no C functions, structs, enums, runtime branches, or direct hardware accesses in the chunk. The exported surface is the set of macro names consumed by display-driver register helpers elsewhere.

The chunk starts in the middle of `C20_PHY_CR1_RAWLANEAON2_DIG_RX_SIGDET_FILT_CTL`, covers a large contiguous range of CR1 PHY RAWLANEAON3 and LANEX TX/RX register fields, and ends in the middle of `C20_PHY_CR1_LANEX_DIG_ANA_XF_TX_ANA_CREG05`.

## APIs And Exported Macros

The API is macro-based. For each hardware register field, the file exposes:

- `...__<FIELD>__SHIFT`: the bit position used to shift a field value into or out of a register word.
- `...__<FIELD>_MASK`: the mask selecting that field in the register word.

Major macro groups visible in this chunk:

- `C20_PHY_CR1_RAWLANEAON2_DIG_RX_*` at lines 115072-115127: tail of RX signal-detect filter control plus RX override/output fields for raw lane AON2.
- `C20_PHY_CR1_RAWLANEAON3_DIG_TX_*` at lines 115128-115494: TX firmware states, SRAM recording controls, startup/continuous algorithm skip flags, fast flags, high-power protection, lane transceiver mode, init power-up status, TX disable override, MPLLA/MPLLB DCC bank data, calibration-done bank summaries, current selected bank/code readbacks, and TX input state.
- `C20_PHY_CR1_RAWLANEAON3_DIG_RX_*` at lines 115495-116552: RX startup calibration/adaptation control, fast flags, VDAC/IDAC offsets, signal detect calibration/filtering, DCC/IQ calibration bank fields, adaptation bank fields, adaptation control registers, CDR detector/recovery settings, RX overrides, RX input state, and RX output signal detect bits.
- `C20_PHY_CR1_LANEX_DIG_ASIC_*` at lines 116553-116775: lane and TX ASIC override/input/output registers. These macros bridge digital lane control to ASIC-facing TX controls such as powerup, reset, clock/data enable, EQ parameters, rate, width, RX detect, LFPS, beacon, PLL selection, spread-spectrum, and status outputs.
- `C20_PHY_CR1_LANEX_DIG_TX_PWRCTL_*` at lines 116776-116959: TX power-control state tables for P0/P0S/P1/P2, power-up timing, TX control, and status.
- `C20_PHY_CR1_LANEX_DIG_TX_DCC_CTL_*`, `TX_STAT_*`, `TX_CLK_ALIGN_*`, `TX_LBERT_*`, `TX_FIFO_CTL` at lines 116960-117080: TX DCC offset/status, statistical counter control, clock alignment, LBERT pattern/test control, level calculation status, and FIFO control.
- `C20_PHY_CR1_LANEX_DIG_ANA_XF_TX_*` at lines 117081-117515: analog-transfer TX override outputs, TX termination overrides, DCC analog calibration controls/data, analog TX status/equalization outputs, analog TX status inputs, and analog control registers `TX_ANA_CREG00` through the beginning of `TX_ANA_CREG05`.

Consumers are expected to combine these macros with register addresses from companion headers and with driver helper macros for read/modify/write operations. This chunk does not define the register addresses themselves.

## Control Flow

There is no executable control flow. The logical flow is declarative and follows register-block order:

1. Continue raw lane AON2 RX signal-detect fields from the previous chunk.
2. Define raw lane AON3 TX state, calibration, and override fields.
3. Define raw lane AON3 RX calibration, adaptation, signal-detect, and override fields.
4. Define lane-generic ASIC TX override/input/status fields.
5. Define lane TX power-control, DCC, statistics, clock alignment, LBERT, FIFO, and analog-transfer fields.
6. Continue into analog TX control register definitions, ending before `TX_ANA_CREG05` is complete.

Any runtime sequencing, polling, or conditional programming of these fields happens in other driver code. From this chunk alone, the intended hardware workflow is visible only through register naming: calibration banks are selected, DCC/IQ/adaptation values are read or overridden, power states and timing are programmed, and analog TX status/configuration fields are exposed.

## State Model

The represented state is hardware register state, not C memory state. Key visible state categories:

- RX signal-detect state: LF/HF signal-detect enable, filter count, hold, override values, and output status.
- TX startup and calibration state: DCC skip controls, fast-mode flags, SRAM recording controls, CCA counters, MPLLA/MPLLB DCC full/half control-range banks, calibration-done bank bits, selected calibration bank, and current DCC code readbacks.
- RX calibration/adaptation state: startup calibration skip flags for VREG, DFE, VREF, VGA, CTLE, offset, IQ, CDR; adaptation skip flags for ATT/VGA/CTLE/DFE/timing/IQ; offset registers for VDAC/IDAC paths; DCC and IQ bank values; adaptation result banks for ATT/VGA/CTLE/DFE taps; and adaptation-done flags.
- ASIC-facing TX state: override enables and values for TX power, reset, rate, PLL selection, EQ, deemphasis, idle, beacon, LFPS, clock/data enables, width, and spread-spectrum controls.
- TX power-control state: pstate programming for P0/P0S/P1/P2, power-up timing stages, clock/data/serial/PLL enables, high-Z, VBOOST, term coefficient and pstate status bits.
- TX diagnostics and analog state: DCC offsets/status, statistics counters, clock-alignment status, LBERT patterns, FIFO unload controls, analog override outputs, termination codes, DCC calibration controls, analog equalization/status readbacks, and analog control registers for clocks, loopback, refgen, oscillator/ATB paths, VBOOST, termination, and PLL clock gates.

Most fields are 16-bit masks with `L` suffix constants. Some fields span full 16-bit words (`0xFFFFL`), while others share words as 1-bit flags or packed 4/8/10-bit values.

## Dependencies And Integration

This header depends only on the C preprocessor. It has no local includes in the chunk and no direct type dependencies.

Integration dependencies are external and convention-based:

- Companion register-address headers must define the register offsets corresponding to these mask/shift names.
- AMD display driver register helpers must apply `SHIFT` and `MASK` consistently when writing or extracting field values.
- Generated naming must match driver tables/macros that reference `C20_PHY_CR1_*` fields. A typo or renamed field is a compile-time break for direct macro users.
- Hardware documentation or the generator source is the authority for field width, signedness, reset semantics, and legal values; this header only exposes positions and masks.

The `RAWLANEAON3` blocks imply lane-instance-specific PHY always-on register definitions, while `LANEX` names imply a lane-generic indexed template. Cross-file code likely maps these templates to per-lane register bases.

## Risks

- The chunk starts and ends mid-register group. A reviewer using only this chunk lacks the full field set for `RAWLANEAON2_DIG_RX_SIGDET_FILT_CTL` and `LANEX_DIG_ANA_XF_TX_ANA_CREG05`.
- These macros are generated constants; manual edits would be high risk because adjacent mask/shift pairs must remain mathematically consistent.
- Reserved-bit masks are exposed. Driver code must avoid using reserved fields as writable control bits unless hardware documentation explicitly allows it.
- Multi-bit fields such as DCC range values, CTLE/VGA/DFE tap values, term codes, pstate values, width/rate fields, and analog control values need legal-range validation in calling code; this header only masks bits and cannot enforce semantic validity.
- Packed banked calibration fields are repetitive across bank 0-3 and MPLLA/MPLLB. Copy/paste or generator defects could silently select the wrong bank or PLL if field names or masks drift.
- Some status and control names are close variants, for example `*_OVRD_IN`, `*_ASIC_IN`, `*_OVRD_OUT`, and `*_STAT_*`. Callers must distinguish override values, override enables, normal inputs, and readback/status bits.
- Several control bits appear to affect PHY analog behavior, PLL clocks, loopback, termination, DCC calibration, VBOOST, and power sequencing. Incorrect writes in external code could destabilize link training or PHY power state transitions.

## Unresolved Cross-Chunk References

- Lines before 115072 contain the beginning of `C20_PHY_CR1_RAWLANEAON2_DIG_RX_SIGDET_FILT_CTL`, including at least the register comment and possibly earlier field definitions. This chunk only sees its latter shift/mask entries.
- Lines after 117515 contain the remainder of `C20_PHY_CR1_LANEX_DIG_ANA_XF_TX_ANA_CREG05`, including masks for the visible fields and likely additional analog control fields.
- Register address definitions, include guards, generation metadata, and broader file organization are outside this chunk.
- Runtime users of these macros are outside this file slice. The actual programming order for calibration, adaptation, pstate transitions, LBERT, statistics collection, and analog override usage must be resolved from driver source chunks that include this header.
- Companion chunks likely define related C20 PHY CR0/CR1 lane groups and other raw lane indices. Cross-chunk comparison is needed to confirm whether AON2/AON3/LANEX field layouts are repeated consistently across lanes and PHY revisions.
