# Chunk Research: chunk_acf002731116_0088

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 212268-214764

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 shift/mask header. It defines C preprocessor constants for C20 PHY CR4 raw-lane always-on digital TX/RX register bit fields, mostly for `RAWLANEAON1` and `RAWLANEAON2`.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, runtime branches, or storage definitions. The visible content is 2,497 source lines with 2,069 `#define` directives and 428 register-comment markers. The chunk starts inside the `C20_PHY_CR4_RAWLANEAON1_DIG_TX_MPLLB_DCC_CTRL_RANGE_BANK_0` definition block, so that register's earlier field lines are outside the requested range, and it ends immediately after the comment for `C20_PHY_CR4_RAWLANEAON2_DIG_RX_ADPT_CTL_17`, before that register's shift/mask definitions.

## APIs And Data Defined

- The public API surface is a large set of generated `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- All visible constants describe 16-bit register fields, with masks expressed as hex literals ending in `L`, for example `0x0001L`, `0x00FFL`, `0xFF00L`, and `0xFFFFL`.
- The slice contains 1,034 visible `__SHIFT` macros and 1,035 visible `_MASK` macros. The one-count mismatch is caused by the requested line range starting at the last mask line of a block whose shift definitions are just before line 212268.
- Field naming preserves the hardware register hierarchy: `C20_PHY_CR4_RAWLANEAON{1,2}_DIG_{TX,RX}_...`. Consumers depend on these exact token names for register-field table initializers and macro pasting.

Major visible register families include:

- `RAWLANEAON1` TX DCC and calibration completion: MPLLB DCC range/full/half banks 0-3, MPLLA/MPLLB per-bank and aggregate calibration done bits, TX DCC range/code readbacks, calibration bank select, and TX disable input.
- `RAWLANEAON1` RX startup and continuous algorithm controls: skip bits for AFE, REF, ATT, VGA, CTLE, IQ, phase, DFE, error, bypass, VGEN, signal detect, DCC, DCC range, full-rate/half-rate, and continuous adaptation/calibration paths.
- `RAWLANEAON1` RX analog calibration offsets and codes: VGEN, signal detect, AFE trim, reference VDAC offsets, DFE VDAC offsets, CTLE/VGA/SLC setup IDAC offsets, AFE ATT/CTLE/VGA/BUF offsets, phase/data/bypass/error VDAC offsets, IQ calibration min/max/reset/adjust, RX DCC range/full/half data/bypass/phase banks 0-3, and aggregate DCC/IQ code readbacks.
- `RAWLANEAON1` RX adaptation results: adaptation IQ limits and slice mode, ATT/VGA/CTLE adaptation banks 0-1, DFE tap 1-5 banks 0-1, DFE tap1 offset components (`DEH`, `DEL`, `DOH`, `DOL`, `EEH`, `EEL`, `EOH`, `EOL`), tap1 offset valid bits, reference error even/odd, and adaptation done bits.
- `RAWLANEAON1` RX/TX equalization interaction and status: TX EQ direction polarity inversions, TX pre/main/post thresholds, raw 16-bit adaptation control registers 0-28, IQ margin range, CDR detector/recovery controls, RX override input/output controls, signal-detect masks/filters, PMA override outputs, RX input bits, and RX output signal-detect status.
- `RAWLANEAON2` TX firmware/control region: firmware state bits, memory breakpoint 2, SRAM recovery controls/address/iteration fields, CCA loop/wait counters, TX startup/continuous algorithm skip controls, fast TX flags, HP protection overrides, lane transceiver mode overrides, initial power-up done, TX disable override, MPLLA/MPLLB DCC banks 0-3, MPLLA/MPLLB calibration done bits, TX DCC code readbacks, calibration bank select, and TX disable input.
- `RAWLANEAON2` RX region: startup/continuous algorithm skip controls, fast RX flags, VGEN/sigdet/AFE/REF/DFE/VGA/CTLE/IQ calibration fields, RX DCC banked and aggregate code fields, IQ controls, adaptation banks 0-1, DFE tap offsets, TX EQ threshold controls, and adaptation control registers 0-16. The next control register comment, `DIG_RX_ADPT_CTL_17`, is visible at the final line, but its field macros are outside this chunk.

## Control Flow

There is no executable control flow in this chunk. The constants influence driver behavior through compile-time macro expansion in register access code:

1. DCN 3.2.0 display/PHY code includes this `*_sh_mask.h` header together with matching offset/base-address headers.
2. Register-table macros or helper functions refer to a field by symbolic name and combine the matching `__SHIFT` and `_MASK` constants with a register offset.
3. Read/modify/write helpers use the mask to isolate a field and the shift to encode or decode field values.
4. The resulting MMIO transactions program or observe C20 PHY lane calibration, adaptation, signal-detect, DCC, TX/RX enable, power-up, and debug state.

Because this file only supplies bit positions and masks, it does not decide when TX/RX calibration, adaptation, or overrides happen. Those sequences are controlled by consumers in display/PHY initialization and link-training paths outside this header.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe state located in hardware registers: TX/RX calibration done flags, DCC calibration banks and aggregate codes, RX adaptation results, signal-detect state, lane mode inputs, override enables, firmware/debug state, and raw adaptation control words.
- Many registers are banked. DCC and calibration fields commonly repeat across banks 0-3, while adaptation result fields in this slice visibly cover banks 0-1.
- Several fields are enable/value pairs, especially override registers such as `RX_DISABLE` with `RX_DISABLE_OVRD_EN`, signal-detect override value/enables, PMA termination/vref override value/enables, TX HP protection override, lane transceiver mode override, and TX disable override.
- Reserved fields are explicitly defined with masks, often covering unused upper bits. Consumers must preserve reserved bits during updates unless the hardware programming model requires a full register write.
- Full-register control words such as `DIG_RX_ADPT_CTL_*` use `VAL` at shift 0 with mask `0xFFFFL`, indicating opaque 16-bit payloads whose internal meaning is not decomposed in this header.

## Dependencies

- This header depends on generated naming consistency with the matching DCN 3.2.0 register offset/base definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`.
- It is part of the AMDGPU display register-map layer under `drivers/gpu/drm/amd/include/asic_reg/dcn`; consumers are expected in AMD display/DCN link, PHY, and resource code rather than in this header itself.
- Register access depends on higher-level AMDGPU/DC helpers that know the MMIO address, perform read/modify/write operations, and apply these shift/mask constants.
- The semantics of C20 PHY lane calibration and adaptation are external to this chunk. The header exposes field names and bit layouts, not the required sequencing, timing, or legal values.
- Adjacent chunks in the same file define the preceding `RAWLANEAON1` MPLLA TX DCC blocks and the following `RAWLANEAON2` RX adaptation controls beyond `ADPT_CTL_17`.

## Risks And Invariants

- Exact generated-register-map fidelity is the primary invariant. A one-bit shift or mask error can silently program the wrong calibration, adaptation, override, or status bit.
- Shift/mask pairs must stay synchronized. For most fields the mask is the shifted bit range implied by the corresponding `__SHIFT`; chunk-local validation must account for the boundary mismatch at line 212268.
- Register and field names are part of the API. Renaming, reordering suffixes, or changing lane instance numbers can break token-pasting consumers even if numeric values are unchanged.
- Banked blocks are highly repetitive. Copy/paste or generator defects can produce plausible but wrong lane/bank constants, especially across `RAWLANEAON1` versus `RAWLANEAON2`, MPLLA versus MPLLB, full versus half rate, and data/bypass/phase DCC fields.
- Reserved masks should not be treated as safe writable fields. They document bit layout but do not imply that software may freely modify those bits.
- Opaque `VAL_MASK 0xFFFFL` adaptation control registers require extra caution: this chunk cannot verify subfield semantics, so consumers must rely on PHY firmware/hardware documentation or established programming sequences.
- The requested range is not a self-contained logical unit. It begins and ends mid-register-block, so automated completeness checks will report false positives unless they merge neighboring chunks.

## Unresolved Cross-Chunk References

- Lines before 212268 contain the beginning of `C20_PHY_CR4_RAWLANEAON1_DIG_TX_MPLLB_DCC_CTRL_RANGE_BANK_0` and the preceding `RAWLANEAON1` MPLLA DCC bank definitions.
- Lines after 214764 contain the field macros for `C20_PHY_CR4_RAWLANEAON2_DIG_RX_ADPT_CTL_17` and subsequent `RAWLANEAON2` RX adaptation/control definitions.
- The matching offset definitions are outside this chunk, so absolute MMIO addresses cannot be resolved here.
- The actual programming sequences for TX/RX DCC calibration, RX startup/continuous adaptation, CDR detector setup, signal-detect filtering, and override handling are in consuming source files outside this generated header.
- Hardware reset values, legal field enumerations, timing constraints, and interactions with PHY firmware are not present in this chunk.
