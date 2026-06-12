# Chunk Research: chunk_b36c12aac14d_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 59667-62032

## Scope

This chunk is a generated-style slice of the DPCS 4.2.2 shift/mask header. It defines preprocessor constants for bitfield positions and masks in DPCSSYS CR2 RAWAONLANEX, SUPX, and LANEX registers. There are no functions, structs, enums, storage objects, includes, conditionals, or executable statements in this range.

The exact range contains 2,140 `#define` lines and 226 visible register comment headers. Most definitions come in `__SHIFT` and `_MASK` pairs for a named field under a `//DPCSSYS_CR2_*` register comment. The range has 1,075 shift definitions and 1,065 mask definitions because it begins inside the final mask of `DPCSSYS_CR2_RAWAONLANEX_DIG_SIGDET_OUT_IN` and ends after two shifts, but before the two masks, for `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1`.

## APIs And Data Defined

This header exports C preprocessor constants consumed by AMDGPU display/DPCS register programming code. The API pattern is:

- `DPCSSYS_CR2_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`: bit offset of a field in a 16-bit register view.
- `DPCSSYS_CR2_<BLOCK>_<REGISTER>__<FIELD>_MASK`: mask for extracting or writing the field.

Major register families visible in this chunk:

- RAWAONLANEX digital lane support: firmware MM/adaptation/calibration config, lane transceiver mode input/override, RX signal detect filter config, and TX DCC config. The first line is only the final reserved mask for the previous `SIGDET_OUT_IN` register.
- SUPX digital reference and MPLL override controls: reference clock source/range, bandgap, HDMI mode, MPLLA/MPLLB divider clocks, HDMI clocks, enable/standby/VCO/fractional-N/SSC/programming fields, SSC peak and step-size split registers, fractional quotient/remainder/denominator, charge-pump proportional/integral controls, and gain-scheduled charge-pump overrides.
- SUPX digital supervisor and ASIC input mirrors: supervisor override/status, prescaler, level override, debug bus selection, MPLLA/MPLLB ASIC input mirrors, divider and HDMI clock ASIC inputs, shared ASIC input, bandgap input, level input, and charge-pump ASIC input mirrors.
- SUPX analog controls: prescaler, RTUNE, bandgap BG1/BG2/BG3, switch power measurement, MPLLA/MPLLB analog misc/override/ATB/control/reserved registers.
- SUPX MPLL power-control and calibration blocks for both MPLLA and MPLLB: override bits, lock/calibration status, DAC max range/output, timers, PCLK stable timers, calibration control, and SSC spread type.
- SUPX clock/reset and RTUNE blocks: bandgap/reference power-up timers, reference VPHUD, RTUNE debug/config/status, RX/TXDN/TXUP set and status values, RTUNE counters, TX calibration code, analog override output mirrors, analog status, bandgap override output, and PMIX override outputs.
- LANEX ASIC lane/TX/RX control and mirror registers: lane loopback overrides, TX override inputs/outputs, RX override inputs/outputs, equalizer override fields, ASIC input mirrors for TX/RX/lane/equalizer/CDR-VCO, OCLA enables, and additional late TX/RX override registers.
- LANEX TX power/control: TX P-state definitions for P0/P0S/P1/P2, TX power-up timing registers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock alignment, and TX LBERT control.
- LANEX RX power/control and calibration: RX P-state definitions for P0/P0S/P1/P2, RX power-up timings, RX VCO calibration control/time/status, XAUI comma mask, RX LBERT control/error count, RX CDR control/status, DPLL frequency, and upper/lower frequency-bound fields.

The chunk is mostly 16-bit field metadata. Common fields include explicit override enable bits (`*_OVRD_EN`, `*_OVR_EN`, `EN`), status/ack bits (`ACK`, `DONE`, `STATE`, `STAT`), analog tuning values (`VCO`, `CP`, `RTUNE`, `SSC`, `DCC`, `VREF`, `VBOOST`), P-state power-control bits, and many `RESERVED_*` masks that preserve unused bit ranges.

## Control Flow

There is no runtime control flow. The preprocessor also has no conditional flow within this line range. The only ordering is the generated hardware-register order:

1. Complete the tail of RAWAONLANEX signal-detect and define RAWAONLANEX firmware, lane mode, RX signal-detect, and TX DCC fields.
2. Define SUPX reference clock, MPLLA/MPLLB override, supervisor, ASIC input, analog, MPLL power-control, clock/reset, RTUNE, and analog output/status field layouts.
3. Define LANEX ASIC override/input/output fields for lane, TX, RX, equalization, and CDR/VCO interfaces.
4. Define LANEX TX power, DCC, clock-align, and LBERT field layouts.
5. Define LANEX RX power, VCO calibration, LBERT, CDR, DPLL frequency, and the start of lower frequency-bound field layouts.

Runtime sequencing, polling, locking, and error handling are all outside this header. Consumers decide when to apply these masks and shifts to hardware register reads or writes.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate driver objects, read MMIO, write MMIO, take locks, or call helpers.

The constants indirectly affect hardware state when included by DPCS/DCE/DCN code that constructs register values. Fields in this chunk control or report:

- Display PHY reference clock, bandgap, prescaler, level, RTUNE, and MPLL configuration.
- MPLLA/MPLLB enable, standby, VCO, dividers, HDMI clock division, fractional-N, spread-spectrum, charge-pump, DAC, timer, and calibration state.
- Per-lane TX/RX enable, reset, rate, width, P-state, low-power, inversion, termination, equalization, CDR, VCO, DCC, clock alignment, loopback, async, beacon, and LBERT test behavior.
- RX/TX power-up timing, calibration timing, done/status values, error counters, and DPLL frequency bounds.

Because this file is only field metadata, every data effect depends on a consumer combining these macros with the matching register offset/address macros and then issuing the actual register access.

## Dependencies

Visible and inferred dependencies:

- Matching DPCS 4.2.2 register offset/address headers provide the register addresses for these field layouts. This chunk supplies only shifts and masks, not MMIO offsets.
- AMDGPU display/DPCS register helpers rely on the naming convention and on pairs of offset macros plus `__SHIFT`/`_MASK` macros to pack, update, and extract register fields.
- Consumer code must use the correct ASIC-family header set. These `DPCSSYS_CR2_*` fields are specific to DPCS 4.2.2 naming/layout and should remain synchronized with generated register metadata for that hardware generation.
- Hardware documentation or the upstream register database is the authority for field semantics. This source slice exposes names, bit positions, and masks but not reset values, access types, write-one-to-clear behavior, timing requirements, or legal enumerations.
- The surrounding include guard, license text, earlier/later register groups, and any file-level generation metadata are outside this requested range.

## Risks And Invariants

- Boundary risk: line 59667 is only `DPCSSYS_CR2_RAWAONLANEX_DIG_SIGDET_OUT_IN__RESERVED_15_2_MASK`; the corresponding comment and non-reserved field shifts/masks are immediately before this chunk.
- Boundary risk: lines 62030-62032 start `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1`, but its `LOWER_FREQ_BOUND_MASK` and `RESERVED_15_10_MASK` are immediately after this chunk.
- Each non-boundary field should have exactly one `__SHIFT` and one `_MASK` definition. Missing, duplicated, or mismatched pairs would break register packing/extraction macros.
- The visible masks are predominantly 16-bit values ending in `L`. Consumers should not infer 32-bit field width from the C literal type suffix; the masks describe low 16-bit register fields in this generated map.
- Reserved masks are part of the contract. Code that performs read-modify-write operations must preserve reserved bits unless hardware documentation says otherwise.
- A/B duplication is extensive for MPLLA/MPLLB, and P-state duplication is extensive for TX/RX P0/P0S/P1/P2. Small generation or copy errors can be hard to see because names and masks differ only by instance letter or P-state.
- Override-enable fields are common. Writing an override value without the corresponding enable bit, or setting an enable bit with stale override value bits, can produce ineffective or unintended PHY programming.
- These definitions cover analog PLL, clock, power, calibration, and DCC surfaces. Wrong field layout can cause display link bring-up failures, unstable clocks, failed CDR/VCO calibration, broken link training, excessive power use, or writes that disturb neighboring reserved fields.
- Status and control names are adjacent in several blocks (`*_OVRD_OUT`, `*_ASIC_IN`, `*_STAT`, `*_CAL`). Consumers must respect access direction; this header alone does not identify read-only versus writable fields.

## Unresolved Cross-Chunk References

- The full `DPCSSYS_CR2_RAWAONLANEX_DIG_SIGDET_OUT_IN` definition starts before line 59667, including its register comment, two signal-detect output fields, and their shifts/masks.
- `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1` continues after line 62032 with the masks for `LOWER_FREQ_BOUND` and `RESERVED_15_10`.
- The next register family after this chunk begins at `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0`, so RX adaptation-control field layouts are outside this report.
- Earlier chunks are needed to understand the preceding RAWAONLANEX signal-detect override/input group and any CR2 register families before this range.
- Later chunks are needed for the rest of RX DPLL/adaptation, additional lane receive controls, and the file-level closeout.
- Register offsets, reset values, legal field values, access permissions, and programming sequences are not present in this shift/mask slice and must be resolved from the matching offset headers, consumers, generated register database, or hardware documentation.
