# Chunk Research: chunk_9e69d6fb145e_0061

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 146632-149122

## Scope

This chunk is a generated AMD DCN 3.2.0 ASIC register shift/mask header segment. It contains preprocessor `#define` constants for C20 PHY CR2 raw lane always-on register fields. The range starts in the middle of `C20_PHY_CR2_RAWLANEAON1_DIG_RX_ADPT_CTLE_BANK_1`, covers the rest of RAWLANEAON1 RX adaptation/control macros, covers a large RAWLANEAON2 TX and RX macro block, and ends at the beginning of RAWLANEAON3 RX calibration-done macros.

The chunk has no functions, structs, enums, executable statements, or runtime data definitions. Its public surface is compile-time macro names that pair register field shifts (`__SHIFT`) with masks (`_MASK`) for driver code that packs, extracts, or updates hardware register bitfields.

## APIs

The visible API is a set of 2076 `#define` macros across about 416 visible register/comment groups. Naming follows the local generated pattern:

- Register group prefix: `C20_PHY_CR2_RAWLANEAON{1,2,3}_...`
- Field shift macro: `<REGISTER>__<FIELD>__SHIFT`
- Field mask macro: `<REGISTER>__<FIELD>_MASK`
- Reserved fields are also named explicitly, for example `RESERVED_15_8`, and expose the unused bit masks used by generated register descriptions.

RAWLANEAON1 coverage is limited to the tail of its RX lane block. It includes RX adaptation DFE tap values, DFE tap1 offsets for data/error high/low paths, tap offset valid bits, IQ adaptation and reference-error readback, RX adaptation-done status, TX equalization direction polarity, threshold/divider controls, 29 generic `DIG_RX_ADPT_CTL_n` full-width values, IQ margin/CDR controls, RX override inputs/outputs, signal-detect controls, PMA override outputs, and RX input/output signal fields.

RAWLANEAON2 is the main complete lane instance visible in this chunk. Its TX-side macros cover firmware state bits, memory breakpoint controls, SRAM recovery controls and counters, CCA loop/wait counters, startup and continuous TX DCC skip controls, fast flags, HP protection override/input, lane transceiver mode override/input, initial power-up done, TX disable override, MPLLA/MPLLB DCC full/half calibration values for banks 0-3, per-bank and aggregate calibration-done bits, DCC range/code readbacks, calibration bank select, and TX input fields.

RAWLANEAON2 RX-side macros cover startup calibration skip controls, startup adaptation skip controls, continuous calibration/adaptation skip controls, fast flags, VGEN/signal-detect/AFE/reference/DFE offsets, setup IDAC offsets, VDAC range selection, AFE CTLE offsets for banks 0-3, DFE phase/data/bypass/error VDAC offsets, IQ calibration limits/reset/adjustment values, RX DCC full/half data/bypass/phase values for banks 0-3, IQ calibration and calibration-done values per bank, selected DCC/IQ code readbacks, IQ adaptation controls and limits, error slicer mode, adaptation values for banks 0 and 1, TX equalization threshold controls, 29 generic adaptation control words, margin/CDR controls, RX override/signal-detect/PMA controls, and RX input/output status fields.

RAWLANEAON3 begins with TX definitions analogous to RAWLANEAON2 and continues into the start of RX calibration definitions. The visible RAWLANEAON3 section includes TX firmware/SRAM/startup/DCC/calibration controls, TX input fields, RX startup/adaptation controls, RX VGEN/signal-detect/reference/AFE/DFE offset controls, IQ calibration parameters, and bank 0 RX DCC/IQ calibration fields. The chunk ends before the full `RAWLANEAON3_DIG_RX_CAL_DONE_BANK_0` definition is visible.

## Control Flow

There is no C control flow. The only ordering is textual preprocessor ordering. Consumers include this header and then refer to the generated macro names directly or through higher-level AMD register helper macros.

The register groups are ordered by lane instance and subsystem:

1. Finish RAWLANEAON1 RX adaptation and RX I/O controls.
2. Define RAWLANEAON2 TX firmware, recovery, startup, DCC calibration, and input controls.
3. Define RAWLANEAON2 RX startup, calibration, adaptation, DCC/IQ, override, and I/O controls.
4. Start RAWLANEAON3 with the same TX pattern, then enter the RX calibration pattern and stop mid-register.

## State

The chunk defines preprocessor state only. It mutates the translation unit macro namespace by adding register field constants. It does not allocate memory, initialize hardware, perform I/O, or update kernel state by itself.

The constants encode 16-bit register field layout. Common state shapes include:

- Single-bit enable/status fields using masks such as `0x0001L`, `0x0002L`, and adjacent reserved masks.
- Packed low/high byte values with shifts `0x0` and `0x8`, masks `0x00FFL` and `0xFF00L`.
- Full-width values using `VAL_MASK 0xFFFFL`.
- Banked calibration/adaptation state replicated across banks 0-3 for DCC/IQ and banks 0-1 for many RX adaptation results.
- Done/valid status fields such as `CAL_FULL_DONE`, `CAL_HALF_DONE`, `RX_ADAPT_DONE`, `DFE_TAP1_OFST_VLD`, `RX_ADPT_IQ_VLD`, `INIT_PWRUP_DONE`, and aggregate TX/RX calibration done bits.

## Dependencies

This header segment depends on the surrounding generated ASIC register header set for register addresses and for the consumers that know how to apply masks and shifts. In the AMD DCN codebase, companion headers usually provide offsets and base-index information, while this `*_sh_mask.h` file provides field layout constants.

The macro names depend on hardware naming conventions for DCN 3.2.0 C20 PHY CR2 raw lane always-on blocks. Correct use depends on matching these masks with the corresponding register address macros from the same ASIC generation and lane instance. RAWLANEAON1, RAWLANEAON2, and RAWLANEAON3 macros are structurally similar but not interchangeable unless the consuming register-address macro also targets the same lane instance.

No library APIs, kernel functions, or local helper functions are referenced directly in this chunk.

## Risks And Edge Cases

- The chunk starts and ends mid-register group. A consumer reading only this range would see complete mask lines for `RAWLANEAON1_DIG_RX_ADPT_CTLE_BANK_1` without the corresponding shift lines, and only the first shift line for `RAWLANEAON3_DIG_RX_CAL_DONE_BANK_0`.
- Generated macro names are long and highly repetitive. Mistyping the lane number, bank number, field family, or `_SHIFT` versus `_MASK` suffix can compile if a different valid macro exists, but would target the wrong hardware bitfield.
- Reserved masks are exposed like ordinary masks. Driver code should generally avoid writing reserved bits unless the broader generated access pattern explicitly requires preserve/mask behavior.
- Many fields are small packed values in 16-bit registers. Incorrect shift/mask pairing can silently truncate or misplace calibration codes, DCC values, adaptation results, or status bits.
- RAWLANEAON2 and RAWLANEAON3 sections mirror each other for many groups. Any manual edit or generated-header drift that affects only one lane instance could create lane-specific behavior differences that are difficult to diagnose at runtime.
- Calibration and adaptation fields encode hardware/firmware state. This header does not document units, signedness, reset values, legal ranges, or sequencing requirements; those semantics must come from hardware specs or consuming driver code.

## Unresolved Cross-Chunk References

- Lines before 146632 contain the comment and `__SHIFT` definitions for `C20_PHY_CR2_RAWLANEAON1_DIG_RX_ADPT_CTLE_BANK_1`; this chunk only includes its mask definitions.
- RAWLANEAON1 earlier TX and RX calibration/adaptation definitions are outside this range, so the full lane 1 pattern cannot be verified from this chunk alone.
- Lines after 149122 contain the remaining `C20_PHY_CR2_RAWLANEAON3_DIG_RX_CAL_DONE_BANK_0` shift/mask definitions and likely continue RAWLANEAON3 RX banked calibration/adaptation definitions.
- Register address macros, base indexes, and higher-level register access helpers are outside this file segment; this report can identify field layout macros but not where each field is read or written.
- Hardware semantics for DCC, IQ, DFE, CTLE, VGA, AFE, CDR, PMA, signal-detect, and firmware state fields are not explained in this header segment.
