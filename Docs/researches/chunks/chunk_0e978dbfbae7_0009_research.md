# Chunk Research: chunk_0e978dbfbae7_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 19460-21880

## Scope

This chunk is generated AMD DPCS 4.2.3 register shift/mask metadata. It contains preprocessor `#define` constants and register-group comments only; there are no functions, structs, enums, local variables, conditionals, or executable statements.

The requested range starts in the middle of `DPCSSYS_CR0_RAWAONLANEX_DIG_FAST_FLAGS_2`, after the corresponding field shift definitions and the first mask, and ends in the middle of `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT`, after two shift definitions but before the reserved shift and all masks. Within the range there are 2,169 `#define` lines, covering 253 define-derived register groups and 252 visible `//<register>` group comments.

## APIs And Data Defined

The API surface is the generated C preprocessor namespace. Each complete field normally has a pair of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, with 16-bit-oriented hexadecimal values using the `L` suffix. These constants are consumed by AMDGPU register helpers and register tables outside this chunk to pack, unpack, write, and poll hardware register fields.

Major visible register families:

- `DPCSSYS_CR0_RAWAONLANEX_DIG_*`: common always-on raw lane digital controls and status. The visible groups cover the tail of fast calibration flags, common-lane RCAL status, TX/RX disable overrides, RX loss-of-signal masking, signal-detect filtering and calibration, RX override outputs, VREF generator enable, calibration code readbacks, RX/TX DCC calibration codes and bank access, MPLL disable/background control, firmware MM/adaptation/calibration config, lane transceiver mode override/input, RX signal-detect config, and TX DCC config.
- `DPCSSYS_CR0_SUPX_DIG_*`: supervisor digital PLL, reference clock, override, ASIC input, power-control, RTUNE, and analog-override output fields. These include ID code halves, refclk override input, MPLLA/MPLLB divider and HDMI clock override/input, MPLLA/MPLLB override input sets, SSC peak and step-size fields, charge-pump/gear-shift overrides, global supervisor and prescaler overrides, level overrides, debug selection, MPLLA/MPLLB ASIC input mirrors, bandgap and CP ASIC inputs, MPLL power-control override/status/timer/calibration/DAC fields, spread-spectrum generator type, clock/reset power-up timing, RTUNE configuration/status/set values, and analog override output/status fields.
- `DPCSSYS_CR0_SUPX_ANA_*`: supervisor analog field definitions for prescaler, RTUNE, bandgap, switch power measurement, MPLLA/MPLLB miscellaneous controls, override, ATB, counter/control, and reserved analog registers.
- `DPCSSYS_CR0_LANEX_DIG_*`: per-lane digital ASIC override/input/output, TX/RX power, DCC, clock-align, LBERT, VCO calibration, RX alignment, and CDR fields. The visible groups include lane/TX/RX override inputs and ASIC input mirrors, equalizer overrides, OCLA, TX power states P0/P0S/P1/P2, TX power-up timers, TX DCC DAC controls, TX clock-align control, TX/RX LBERT control/error count, RX power states P0/P0S/P1/P2, RX power-up timers, RX VCO calibration controls/timers/status, XAUI comma mask, and RX CDR controls through the first two `RX_CDR_STAT` shift fields.

## Control Flow

There is no local runtime control flow. Inclusion of this header only exposes constants to C preprocessing.

The effective external flow is driven by AMDGPU display/PHY code that selects a DPCS register address from companion generated offset headers, combines a field value with these `__SHIFT` and `_MASK` constants, then reads or writes MMIO through register helper macros. For status fields, outside code supplies polling, timeout, locking, sequencing, and error handling; this chunk only names bit positions and masks.

## State And Data Effects

This chunk allocates no storage and mutates no software or hardware state by itself. The constants model hardware register state and indirectly affect hardware behavior when used by consumer code.

The visible fields describe several kinds of hardware state:

- Calibration and tuning state for RX signal detect, DCC, VREF, RTUNE, RCAL, MPLL, and RX VCO calibration.
- Override-enable/value pairs for clocks, PLLs, TX/RX disable, TX/RX analog controls, signal detect, lane mode, power controls, and ASIC-facing pins.
- Power sequencing state and timing constants for MPLL, bandgap/reference clocks, TX power-up, and RX power-up.
- Status/readback state for MPLL lock/calibration, RTUNE, analog outputs, RX/TX ASIC outputs, RX VCO FSM/done/frequency/counter state, LBERT error counts, and CDR gain status.
- Banked or indexed hardware access points, such as TX DCC bank address/data and TX DCC power-control bank controls.

Incorrect use of these constants can alter link bring-up, PLL lock, spread-spectrum behavior, DisplayPort/HDMI PHY timing, analog calibration, signal detect/loss-of-signal reporting, lane power sequencing, or BERT/CDR diagnostics.

## Dependencies

- The chunk depends on the larger generated header context and its include guard, license, and earlier definitions outside this range.
- These macros are meaningful only with matching DPCS 4.2.3 register address/base definitions in companion generated headers. This mask header slice does not define MMIO offsets.
- Consumer code depends on the exact generated naming contract that pairs `<REGISTER>__<FIELD>__SHIFT` with `<REGISTER>__<FIELD>_MASK`. Renaming, deleting, or normalizing these macros can break textual references in generated register lists or driver code.
- The visible `CR0` naming indicates one DPCS instance/lane-controller namespace; related chunks or files likely provide other instances or surrounding block metadata.
- Hardware semantic dependencies, such as whether a field is read-only, write-one-to-clear, self-clearing, latched, or timing-sensitive, are not encoded here and must be supplied by hardware documentation or the driver sequences that consume these constants.

## Risks And Invariants

- Bitfield integrity is the primary invariant. For each complete field, the mask must match the shift and field width. A one-bit error can corrupt adjacent analog or link-training controls during read/modify/write operations.
- The chunk starts mid-register at `DPCSSYS_CR0_RAWAONLANEX_DIG_FAST_FLAGS_2`; the shift definitions and `FAST_RX_CONT_CAL_ADAPT_MASK` are before line 19460. This range alone cannot validate that full register group.
- The chunk ends mid-register at `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT`; line 21880 has only `FRUG_VALUE__SHIFT`. The reserved shift and all masks are after the requested range.
- Many fields use paired `*_OVRD_VAL` and `*_OVRD_EN` bits. Consumer code must coordinate value and enable bits atomically enough for the hardware sequence; this header cannot enforce that.
- Repeated MPLLA/MPLLB and TX/RX power-state blocks are highly similar but not interchangeable. Manual edits risk copying a field from the wrong PLL or lane direction.
- `RESERVED_*` fields are explicitly defined with masks in many groups. Register writes must preserve or intentionally handle reserved bits according to the hardware contract; the header does not distinguish safe writable fields from reserved fields beyond names.
- Status fields such as `*_DONE`, `*_LOCK`, `*_FSM_STATE`, `*_CORRECT`, `*_UP`, `*_ACK`, and error counters may be transient or latch-on-read/write-sensitive. Polling semantics are unresolved outside this slice.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the full `DPCSSYS_CR0_RAWAONLANEX_DIG_FAST_FLAGS_2` group, including its comment, all shifts, and the first mask.
- The following chunk is needed to complete `DPCSSYS_CR0_LANEX_DIG_RX_CDR_STAT` and to continue the RX DPLL frequency/bounds and adaptation-control groups that begin after line 21880.
- The file-level include guard, generation provenance, and any address-block comments before this range are outside the chunk.
- Matching register offset macros, base-index tables, and AMDGPU/DC helper macros are outside this line range, so this report cannot identify exact MMIO addresses or runtime call sites.
- Actual hardware programming sequences for PLL setup, spread-spectrum configuration, RTUNE, TX/RX power transitions, DCC calibration, VCO calibration, LBERT, and CDR tuning are in consumer driver code or hardware docs outside the requested source range.
