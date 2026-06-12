# Chunk Research: chunk_db64e2457805_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 80994-83487

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 shift/mask header. It contains C preprocessor field definitions for C20 PHY CR0 lane digital/ASIC registers, mostly under `C20_PHY_CR0_RAWLANEAON2`, `C20_PHY_CR0_RAWLANEAON3`, and the beginning of `C20_PHY_CR0_LANEX`.

The content is data-only. It defines 2,076 `#define` macros: 1,038 `__SHIFT` constants and 1,038 `_MASK` constants, grouped by 418 register comment headers. There are no functions, structs, enums, typedefs, includes, conditionals, or executable statements in this requested range.

The line range starts at the final mask macro for `C20_PHY_CR0_RAWLANEAON2_DIG_RX_SETUP_REF_CTLE_IDAC_OFST`, whose comment and first three field macros are in the previous chunk. It ends after the first shift macro for `C20_PHY_CR0_LANEX_DIG_ASIC_TX_ASIC_IN_2`, whose remaining shifts and masks continue in the next chunk.

## APIs And Data Defined

The API surface is a generated macro contract for register bitfields. Consumers use these names to compose values for MMIO register writes and to extract fields from MMIO register reads.

Each visible register block has a comment line naming the register, followed by one or more field macros:

- `C20_PHY_CR0_*__<FIELD>__SHIFT` gives the least significant bit position of a field.
- `C20_PHY_CR0_*__<FIELD>_MASK` gives the already-shifted mask for that field.
- Most registers are 16-bit shaped, with masks ending in `L`, such as `0x00FFL`, `0xFF00L`, `0x0001L`, or `0x8000L`.
- Reserved fields are still defined, usually as `RESERVED_15_8`, `RESERVED_15_2`, `RESERVED_15_9`, or similar, so full-register layout is explicit.

Major visible register families are:

- `RAWLANEAON2` RX analog/front-end and equalization fields, including setup reference VGA/CTLE IDAC offsets, VDAC range selection, AFE attenuation/CTLE/VGA/buffer offsets, DFE phase/data/bypass/error VDAC offsets, IQ calibration limits and adjustment, and DCC calibration banks.
- `RAWLANEAON2` RX DCC and IQ calibration bank fields for banks 0-3, including full/half-rate control range, common-mode and differential values, bank select, live code readback-style fields, calibration done bits, and IQ control fields.
- `RAWLANEAON2` RX adaptation fields, including ATT/VGA/CTLE banks, DFE tap banks, per-subphase tap1 offsets (`DEH`, `DEL`, `DOH`, `DOL`, `EEH`, `EEL`, `EOH`, `EOL`), offset-valid flags, adaptation IQ/reference-error reporting, and adaptation done status.
- `RAWLANEAON2` RX algorithm/control/status fields, including TX EQ direction/polarity controls, threshold fields for TX pre/main/post decisions, `ADPT_CTL_0` through `ADPT_CTL_28`, IQ margin range, CDR detector/recovery controls, override input/output registers, signal-detect mask/filter controls, PMA override output, RX input, and RX output.
- `RAWLANEAON3` TX firmware, SRAM recovery, startup/continuous algorithm, fast flag, high-priority protection, lane transceiver mode, power-up, override, MPLLA/MPLLB DCC calibration, DCC code readback, calibration bank select, and TX input fields.
- `RAWLANEAON3` RX startup calibration/adaptation, continuous algorithm, fast flags, analog/front-end offsets, DCC/IQ calibration banks, DCC code/readback fields, IQ controls, adaptation banks, TX EQ thresholding, adaptation controls, CDR, overrides, signal detect, PMA output, RX input, and RX output fields. This closely mirrors the `RAWLANEAON2` RX layout with lane-AON3-specific prefixes.
- `LANEX` ASIC-facing lane and TX override/interface fields, including lane loopback/transceiver-mode overrides, TX clock/reset/invert/data/REQ/LPD/PSTATE/rate/width/MPLL override fields, equalization cursor overrides, DCC bypass/control overrides, TX deskew/driver/vreg/update controls, TX override outputs, lane ASIC inputs, and the beginning of TX ASIC input registers.

Representative field layouts visible in the chunk include:

- Simple low-byte value plus upper-byte reserved layouts, for example many `*_IDAC_OFST` and `*_VDAC_OFST` registers use field mask `0x00FFL` and reserved mask `0xFF00L`.
- Two 8-bit fields packed into one register, such as full/half rate, common-mode/differential, or high/low subfields.
- Four-bit nibbles for control ranges, such as DCC full and half values in bits 0-3 and 4-7.
- Single-bit done/enable/override flags packed across the 16-bit register.
- Multi-bit state fields such as `PSTATE`, `RATE`, `WIDTH`, `LANE_XCVR_MODE`, `CALIB_STS`, cursor values, and `IBOOST_LVL`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order.

The indirect consuming flow is:

1. DCN 3.2.0 display or PHY code includes this shift/mask header alongside the matching offset header.
2. Register access helpers select a register offset from `dcn_3_2_0_offset.h`.
3. Field update/read helpers use the `__SHIFT` and `_MASK` macros from this file to encode or decode register fields.
4. The resulting values program or inspect PHY lane RX/TX calibration, adaptation, override, signal-detect, and ASIC interface state.

This chunk can therefore affect runtime behavior only through compile-time constants. A wrong mask or shift can cause a later read-modify-write to touch the wrong bits even though the C control path is elsewhere.

## State And Data Effects

The chunk itself owns no mutable state and performs no reads or writes. Its constants describe hardware state fields.

State represented by the visible macros includes:

- RX analog and equalizer calibration state: AFE offsets, DFE VDAC offsets, IQ calibration ranges, DCC codes, calibration done bits, adaptation banks, and adaptation completion flags.
- RX algorithm state: startup/continuous adaptation controls, fast flags, CDR detector and recovery timing, signal-detect enable masks and filters, and PMA/RX override outputs.
- TX calibration and algorithm state: firmware state fields, SRAM recovery counters/addresses, CCA wait/startup counters, startup/continuous algorithm controls, MPLLA/MPLLB DCC values, and TX calibration done bits.
- ASIC interface state: lane loopback and transceiver mode, TX clock/reset/data-enable/request/LPD/PSTATE/rate/width/MPLL selections, TX equalization cursors, DCC bypass/range, deskew controls, driver/vreg/update controls, and TX/ASIC acknowledgement/status fields.

The repeated banked structures imply hardware snapshots or selectable calibration banks. For example, DCC/IQ calibration banks 0-3 have repeated field layouts, and adaptation banks 0-1 have repeated ATT/VGA/CTLE/DFE/IQ/ref-error/done layouts. The macros do not define selection policy; they only expose the bit positions used by policy code outside this header.

## Dependencies

- This header depends on the generated register naming convention used across AMD DCN ASIC headers. The source of truth for the numeric layouts is external to this chunk, likely the ASIC register database that generated `dcn_3_2_0_sh_mask.h`.
- Consumers need the matching offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`; this chunk supplies fields but not register addresses.
- Register access code elsewhere in the AMDGPU DC/display stack supplies the read/write/update helpers and token-pasting macros that combine register names, shifts, and masks.
- The field names depend on hardware concepts not defined here: C20 PHY, CR0, raw lane always-on blocks, lane-X ASIC bridge, RX/TX AFE/DFE/DCC/IQ/CDR/SIGDET calibration, and MPLLA/MPLLB.
- Neighbor chunks are required to see complete register blocks at both boundaries and to verify whether the same layout repeats for additional lanes or later power-control groups.

## Risks And Invariants

- Exact macro names are part of the public compile-time API. Token-pasting users can fail to compile if a register or field suffix changes, even when the numeric value is unchanged.
- Shift/mask pairs must remain consistent. For every complete field in this chunk, the mask must correspond to the width implied by the field and its shift; there is no local runtime validation.
- Reserved masks are significant because read-modify-write helpers may use named masks to preserve or avoid reserved bits. Treating reserved fields as writable without hardware guidance is risky.
- The line range begins and ends mid-register. A chunk-local completeness checker must not flag line 80994 or line 83487 as isolated errors without consulting adjacent chunks.
- Repeated bank layouts are easy to copy incorrectly. Bank number, lane-AON prefix, and PLL prefix differences are semantically important even when masks are numerically identical.
- Many fields are packed into 16-bit registers. Off-by-one shifts or masks can overlap neighboring enable/value bits, for example override value vs override enable pairs or multi-bit fields adjacent to single-bit flags.
- Generated formatting has semantic value for maintainability: comments delimit register blocks, while macro suffixes delimit fields. Bulk edits that disturb this regular shape make later generation diffs and audits harder.

## Unresolved Cross-Chunk References

- Lines before 80994 contain the comment and shift/mask definitions for `C20_PHY_CR0_RAWLANEAON2_DIG_RX_SETUP_REF_CTLE_IDAC_OFST`; this chunk only sees its final reserved mask.
- Lines after 83487 contain the remaining definitions for `C20_PHY_CR0_LANEX_DIG_ASIC_TX_ASIC_IN_2`, including `TX_POST_CURSOR`, reserved bits, and the masks for the register.
- Later chunks are needed to see the rest of the `LANEX` ASIC TX input/output and TX power-control register field definitions that begin immediately after this range.
- Offset macros, base-index data, and the actual call sites that program these fields are outside this file slice, so this chunk cannot confirm absolute MMIO addresses or which fields are read-only, write-only, latched, or write-one-to-clear.
- The generator metadata or hardware register specification is not present, so field access permissions, reset values, and legal enum values for multi-bit fields remain unresolved.
