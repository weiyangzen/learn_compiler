# Chunk Research: chunk_621ac3ce71ad_0092

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 222084-222948

## Scope

This chunk is the final part of a generated AMD DCN 3.2 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, includes, or executable statements. The line range has 710 visible `#define` lines plus the file-closing `#endif` at line 222948.

The macro API follows the generated register-field naming scheme:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Most masks are 8-bit or 16-bit fields with an `L` suffix, although the macros are plain integer constants usable in compile-time expressions and register read/modify/write helpers.

## Register Groups Covered

The chunk starts in the tail of `C20_PHY_CR4_RAWLANEAONX_DIG_RX_DFE_DOL_TAP1_OFST_BANK_1`, with only two mask definitions visible at lines 222084-222085. The preceding comment and shifts for that register are outside the requested range.

The first complete group covers CR4 always-on raw-lane RX adaptation and status fields:

- DFE tap-1 offset banks for `EEH`, `EEL`, `EOH`, and `EOL`, plus `DFE_TAP1_OFST_VLD_BANK_1`.
- RX adaptation readback/status registers such as `RX_ADPT_IQ_BANK_1`, `RX_ADPT_REF_ERR_BANK_1`, and `RX_ADAPT_DONE_BANK_1`.
- TX equalization helper controls for RX adaptation, including direction polarity, pre-divider, main ATT/VGA thresholds, post boost threshold, and post tap-1 threshold.
- `RX_ADPT_CTL_0` through `RX_ADPT_CTL_28`, each exposing a full 16-bit `VAL` field.
- RX IQ margin, CDR detector and recovery controls, RX input override controls, signal-detect filtering, PMA override outputs, and current RX input/output signal state.

The next two generated address blocks define lane-local `PIPE4_UPCSLANE_PIPE_LPC_PHY` field layouts:

- `c20_phy_lane0_pipe4_rdpcspipemsgbusind` from line 222373 through line 222658.
- `c20_phy_lane1_pipe4_rdpcspipemsgbusind` from line 222661 through line 222946.

Lane 0 and lane 1 expose the same visible register families: RX margin controls, elastic buffer control, RX control/status, TX control fields, HDP TX control fields, common control, VDR read/write address/data windows, custom SERDES/HDMI/width/LFPS controls, TX EQ override registers for G1/G2/HDP, recalibration bank selection, recalibration force/skip controls, deskew override controls, and recalibration/deskew override enables.

## APIs

The only API surface is the macro set. Downstream code can use these constants to pack, clear, test, or extract hardware register fields:

- `__SHIFT` values identify the least-significant bit for a field.
- `_MASK` values identify the already-positioned bit mask for the same field.
- Full-register 16-bit value fields use masks like `0xFFFFL`, especially the `RX_ADPT_CTL_*__VAL_MASK` series.
- One-bit enable/status fields use masks like `0x01L`, `0x0001L`, or shifted single-bit values.
- Multi-bit fields define compact ranges such as 6-bit TX EQ coefficients, 7-bit margin offsets, 8-bit VDR data/address bytes, 12-bit recovery time, and 2-bit recalibration bank selectors.
- Reserved bits are exposed as `RESERVED*` macros, preserving the generated bit layout but not making those bits safe for arbitrary writes.

No register address constants are defined in this range. These field macros must be paired with the matching DCN 3.2 address definitions from the corresponding generated offset header or another chunk of this file set.

## Control Flow

There is no C runtime control flow. The meaningful ordering is declarative and generated:

1. A register comment names the register namespace.
2. Shift macros list bit positions for each field.
3. Mask macros list the corresponding field masks.
4. The next register comment starts a new field namespace.

Hardware-control concepts are visible in the names but are not implemented here. Examples include start/reset bits for RX margining, EQ-training progress/status bits, VDR read/write data paths, recalibration force/skip enables, deskew enables, and value-plus-enable override pairs.

## State Represented

The CR4 always-on raw-lane RX portion represents adaptation and physical receiver state:

- DFE offset values and validity for tap-1 slicer/edge variants.
- RX adaptation IQ, reference-error, and done status.
- TX EQ direction and threshold data used by RX adaptation logic.
- CDR detector enable/mode/recovery timing.
- RX termination, signal-detect, VREF, and PMA override/input/output state.

The lane 0 and lane 1 LPC PHY blocks represent per-lane control and sideband-access state:

- RX margining state: start, voltage/timing mode, destructive margining, sample/error counter resets, margin offset, and margin direction.
- RX link state: elastic buffer depth/mode, polarity, EQ training, IO recalibration, EQ valid/in-progress, invalid request, block alignment, and elastic buffer reset.
- TX electrical settings: deemphasis split across low/mid/high chunks, disable-single-TX, local preset index, full-swing/low-frequency coefficients, margin, swing, and HDP-specific equivalents.
- VDR sideband windows: low/high write and read addresses plus low/high data bytes.
- Link mode/rate state: DP custom SERDES rate, pixel clock gate, DP/FRL mode flags, HDMI rate, custom width, and LFPS electrical-idle timer.
- Calibration and deskew state: TX EQ override enables for G1/G2/HDP, recalibration bank select, force/skip controls for MPLLA/MPLLB/TX/RX, lane-to-lane and clock deskew controls, and top-level recalibration/deskew override enables.

## Dependencies

This chunk depends on the surrounding generated header convention rather than local C declarations. Consumers need:

- The matching register address macros for `C20_PHY_CR4_RAWLANEAONX` and `C20_PHY_LANE{0,1}_PIPE4_UPCSLANE_PIPE_LPC_PHY` registers.
- Register access helpers that correctly apply `MASK` and `SHIFT` constants.
- Hardware documentation or generated metadata for reset values, read/write permissions, self-clearing behavior, and legal enumerated values.
- Cross-lane consistency: lane 0 and lane 1 definitions are parallel, so code that iterates lanes should map the proper address block while using the corresponding lane-prefixed field names or generated tables.

Representative searches for several exact macros from this chunk did not find non-header users in the local AMD DRM tree, so direct consumers may be generated tables, aliases, or out-of-range code not visible in this chunk.

## Risks

- The range starts mid-register. Lines 222084-222085 are only the final masks for `C20_PHY_CR4_RAWLANEAONX_DIG_RX_DFE_DOL_TAP1_OFST_BANK_1`; a complete register reconstruction must merge with the previous chunk.
- Reserved-bit masks are numerous. Runtime code should preserve reserved bits unless the hardware specification explicitly allows writes.
- Override controls often use value and enable bits together. Setting a value bit without the matching override-enable bit may do nothing; leaving an enable asserted can prevent firmware or hardware state machines from controlling the PHY.
- VDR address/data fields are byte-oriented and split into low/high registers. Callers must preserve ordering and transaction semantics that are not described by these masks.
- Recalibration, skip, force, and deskew fields can affect PHY bring-up and link reliability. Incorrect writes can bypass calibration or force stale calibration banks.
- The lane 0 and lane 1 blocks are nearly identical but independently named. Copy/paste or table-generation mistakes can mix lane prefixes with the wrong address block.
- This is the end of the header. A missing or misplaced `#endif` would affect all including translation units; in this chunk the visible `#endif` closes the file at line 222948.

## Unresolved Cross-Chunk References

- `C20_PHY_CR4_RAWLANEAONX_DIG_RX_DFE_DOL_TAP1_OFST_BANK_1`: only two mask macros are visible in this chunk; the comment and shift macros are in the preceding chunk.
- Earlier `C20_PHY_CR4_RAWLANEAONX` RX adaptation bank definitions are implied by the continuation at line 222084 but not visible here.
- Register address definitions for every register named here are outside this requested range.
- Access semantics, legal field values, reset values, and firmware sequencing requirements are not encoded in these macros.
- The file ends in this chunk, so there is no following chunk for this source file after line 222948.
