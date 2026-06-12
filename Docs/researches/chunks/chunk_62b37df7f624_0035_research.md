# Chunk Research: chunk_62b37df7f624_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 81105-83478

## Scope

This chunk is a generated AMD DPCS 4.2.2 register-field mask/shift header segment. It contains only preprocessor symbols, grouped by comment headers naming hardware registers. The visible symbols expose 16-bit register bit layouts for the CR3 lane (`DPCSSYS_CR3_LANEX_*`) and raw lane (`DPCSSYS_CR3_RAWLANEX_*`) portions of DPCS. There are no functions, structs, includes, or executable statements in this range.

The range starts in the middle of `DPCSSYS_CR3_LANEX_DIG_ASIC_RX_OVRD_IN_6` mask definitions and ends in the middle of the IRQ-control register family after `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_ADAPT_DIS_IRQ`.

## APIs And Exported Surface

The exported API is a set of `#define` constants. Each register field generally has two related symbols:

- `<register>__<field>__SHIFT`: the bit offset used when packing or unpacking a field.
- `<register>__<field>_MASK`: the bit mask used to isolate or update the field in a 16-bit register value.

The main visible register families are:

- `DPCSSYS_CR3_LANEX_DIG_ASIC_*`: ASIC-facing TX/RX override input/output and OCLA controls for lane-3 digital logic.
- `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_*`: TX power-state definitions for `P0`, `P0S`, `P1`, `P2`, TX power-up timing, DCC CR-bank access, DCC DAC control, TX clock alignment, and TX LBERT.
- `DPCSSYS_CR3_LANEX_DIG_RX_PWRCTL_*`: RX power-state definitions for `P0`, `P0S`, `P1`, `P2` plus RX power-up timing.
- `DPCSSYS_CR3_LANEX_DIG_RX_VCOCAL_*`: RX VCO calibration controls, timing, and status fields.
- `DPCSSYS_CR3_LANEX_DIG_RX_CDR_*` and `DPCSSYS_CR3_LANEX_DIG_RX_DPLL_*`: CDR and DPLL control/status/bounds fields.
- `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration, resets, status, DAC selections, slicer/DFE offsets, CR-bank address/data, and related thresholds.
- `DPCSSYS_CR3_LANEX_DIG_RX_STAT_*`: pattern matching, statistic control, sample counts, statistic counters, and stop/control fields.
- `DPCSSYS_CR3_LANEX_DIG_MPHY_*`: MPHY RX PWM, low-speed termination, and PWM clock-stability controls.
- `DPCSSYS_CR3_LANEX_DIG_ANA_*` and `DPCSSYS_CR3_LANEX_ANA_*`: digital-to-analog override/status definitions for TX/RX power, term codes, equalization, VCO, calibration, AFE, scope, slicer, signal-detect, ATB measurement, and reserved analog fields.
- `DPCSSYS_CR3_RAWMEM_*`: raw ROM/RAM data masks for common bank 0 row 0.
- `DPCSSYS_CR3_RAWLANEX_DIG_PCS_XF_*`: raw lane PCS transfer interface definitions for TX/RX override inputs, PCS inputs/outputs, adaptation acknowledgements/FOM, TX pre/main/post direction values, ATE overrides, termination controls, and RX equalization overrides.
- `DPCSSYS_CR3_RAWLANEX_DIG_FSM_*`: raw lane FSM override/status, fast-mode calibration/adaptation bypass flags, common calibration status, lock bits, DCC status, OCLA enables, TX EQ update flag, and RX IQ phase offset.
- `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_*`: IRQ request/status bits for reset return, RX reset, RX request, RX rate, RX pstate, RX adaptation request, and RX adaptation disable.

## Control Flow

There is no runtime control flow in this chunk. Any control flow is indirect and occurs in code that includes this header and uses these constants to perform register read/modify/write operations.

The visible field layout still implies hardware sequencing domains:

- TX path control moves through override input/output fields, power-state bits, power-up timing, DCC DAC programming, clock alignment, equalization overrides, and analog TX status.
- RX path control moves through power-state bits, VCO calibration, CDR/DPLL tuning, adaptation configuration/status, statistic collection, analog RX overrides, and PCS/FSM/IRQ state.
- Raw PCS/FSM fields expose lower-level handshake surfaces such as request, acknowledgement, reset, pstate, rate, width, adaptation request/acknowledge, fast-calibration flags, common-calibration done bits, and interrupt latches.

## State And Data Model

All state represented here is external hardware register state. The header does not allocate or own memory. The constants describe:

- Bit positions from `0x0` through `0xf`, matching 16-bit DPCS register words.
- Single-bit enable/status flags such as override enables, reset bits, done flags, ACK bits, fast-mode selectors, lock bits, and IRQ bits.
- Multi-bit packed fields such as rate, width, pstate, timing counters, DPLL/VCO frequency values, CTLE/VGA/DFE adaptation values, ATB measurement selectors, term codes, EQ settings, and statistic counters.
- Reserved or `NC` fields that drivers should preserve unless hardware documentation says otherwise.

The chunk uses `L`-suffixed hexadecimal masks such as `0x0000FFFFL`, so consumers can combine these macros in integer expressions without depending on implicit small integer width.

## Dependencies And Integration

This chunk depends on the generated naming contract shared with the companion DPCS register address header and with AMDGPU/DC register access helpers. The symbols are not useful alone: callers need register addresses from adjacent generated headers and helper macros or functions that shift, mask, and write fields.

Likely consumers are AMD DRM display/PHY bring-up, link training, diagnostics, and low-level register programming code under the AMDGPU driver. The raw-lane and lane-analog definitions are especially tied to hardware firmware/BIOS programming guides or generated register databases rather than handwritten driver logic.

No local includes are visible in this chunk, and no external C symbols are referenced directly.

## Risks And Edge Cases

- The line range begins and ends inside larger register groups. A per-file merge must reconcile the preceding `RX_OVRD_IN_6` definition start and the following IRQ clear/status definitions.
- Because this is generated ABI-like data, a wrong shift or mask silently changes hardware programming. Manual edits are high risk even though the file has no executable logic.
- Many writable-looking fields are paired with `_OVRD_EN`, `_SELF_CLEAR_DISABLE`, reset, or clock pulse fields. Incorrect read/modify/write handling in consumers can unintentionally trigger hardware pulses or leave overrides enabled.
- Reserved and `NC` masks are defined explicitly. Consumer code should avoid writing arbitrary values through these fields unless the hardware contract requires it.
- Naming contains generator artifacts and possible misspellings such as `ORVD`, `TRESH`, `DON`, and lowercase analog field names. Consumers must use exact macro names; cleanup-style renaming would break includes.
- The macros assume 16-bit register layouts, but C expressions may be evaluated in wider integer types. Callers still need to mask values before shifting into fields.
- Several fields span split registers, such as TX VCM hold time, VBOOST disable time, TX EQ leg pull enable/direction, RX pattern match high/low pieces, and VCO/reference load values. Callers must coordinate writes across the companion registers.

## Unresolved Cross-Chunk References

- The source immediately before line 81105 contains the `DPCSSYS_CR3_LANEX_DIG_ASIC_RX_OVRD_IN_6` comment and shift definitions corresponding to the masks that open this chunk.
- The source immediately after line 83478 continues the IRQ-control family with clear/status definitions, beginning with `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_RESET_IRQ_CLR`.
- Register address definitions for all named registers are outside this chunk, probably in a companion `*_dpcs_4_2_2_offset.h` or address header.
- Whole-file context is needed to confirm whether CR0/CR1/CR2/CR3 lane macro blocks are mechanically repeated and whether any aliases or duplicate field names exist elsewhere in the file.
