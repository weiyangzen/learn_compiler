# Chunk Research: chunk_8526143ad718_0089

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 214765-217217

## Scope

This chunk is a data-only slice of the generated DCN 3.2.0 register shift/mask header. It defines C preprocessor constants for bit positions and bit masks in AMD C20 PHY CR4 register fields. The visible range starts in the middle of the `C20_PHY_CR4_RAWLANEAON2_DIG_RX_ADPT_CTL_17` register-field block and ends at the first field shift for `C20_PHY_CR4_LANEX_DIG_ANA_XF_TX_ANA_CREG02`, so both edges are cross-chunk continuations.

The range contains no functions, structs, enums, inline helpers, or executable C statements. It is a macro API used by register-access code elsewhere to pack, mask, update, and decode 16-bit PHY register fields.

## APIs And Data Defined

The public API surface is 2,115 visible `#define` lines, organized under 338 register comment markers. Most registers define paired macros named like:

- `C20_PHY_CR4_<block>_<register>__<field>__SHIFT`
- `C20_PHY_CR4_<block>_<register>__<field>_MASK`

There are 1,058 visible `__SHIFT` macros and 1,057 visible `_MASK` macros. The mismatch is because the line range ends after `C20_PHY_CR4_LANEX_DIG_ANA_XF_TX_ANA_CREG02__TX_ANA_ATB_VCM__SHIFT` and before that field's mask.

Major visible register families:

- Tail of `RAWLANEAON2` RX adaptation and status: `DIG_RX_ADPT_CTL_17` through `DIG_RX_ADPT_CTL_28`, IQ margin range, CDR detector/recovery, RX override input/output, PMA override output, RX input, and RX signal-detect output.
- `RAWLANEAON3` TX firmware, SRAM recovery, startup/continuous algorithm, fast-path, lane mode, TX override, MPLLA/MPLLB DCC calibration banks, calibration-done flags, DCC code registers, and TX input state.
- `RAWLANEAON3` RX calibration and adaptation: startup skip controls, continuous skip controls, fast flags, VGEN/sigdet/ref/DFE/AFE offsets, RX DCC full/half data/bypass/phase banks 0-3, IQ calibration limits and bank results, adaptation banks 0-1, DFE tap offset validity, TX equalization feedback thresholds, 29 raw `DIG_RX_ADPT_CTL_*` words, CDR controls, and RX override/status signals.
- `LANEX` ASIC-facing lane/TX controls: lane loopback and transceiver mode override, TX override inputs 0-5, TX override output, ASIC lane input, TX ASIC inputs/outputs, and TX misc override.
- `LANEX` TX power and timing controls: TX P-state bitmaps for `P0`, `P0S`, `P1`, and `P2`, power-up timing registers 0-5, TX control/status, TX DCC IDAC offset controls, and TX DCC FSM status.
- `LANEX` TX statistic, clock-align, and test controls: statistic load/sample/count registers, calibration comparator clock control, statistic stop, TX clock-align controls/status, LBERT control and pattern words, level-calculation status, and TX FIFO control.
- `LANEX` analog transfer/status controls: analog TX override outputs, termination-code override, analog DCC enable/config/calibration controls, TX equalization override/status fields, analog status outputs, analog status inputs, and analog control registers `CREG00`, `CREG01`, plus the first field of `CREG02`.

Field widths are encoded only by mask constants. Common patterns include single-bit controls (`0x0001L`, `0x0002L`), low/high byte fields (`0x00FFL`/`0xFF00L`), full 16-bit raw values (`0xFFFFL`), low 4/5/7/8/10/12/13-bit numeric ranges, and reserved masks covering unused upper bits.

## Control Flow

There is no runtime control flow in this chunk. The visible content affects control flow indirectly through compile-time register-field metadata:

1. DCN 3.2.0 display or PHY code includes this generated `*_sh_mask.h` header and the matching generated offset header.
2. Register helper macros paste register and field names into `__SHIFT` and `_MASK` constants.
3. Callers shift field values by `__SHIFT`, mask them with `_MASK`, and merge them into MMIO register values.
4. Hardware state machines then react to the programmed field values, such as TX/RX calibration, adaptation, CDR detection, power sequencing, clock alignment, LBERT testing, analog overrides, or lane loopback.

The ordering in the header is not executable, but it mirrors the generated register database and matters for reviewers and generators that compare adjacent repeated register blocks.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. Its constants describe hardware state fields that consumers may read or write.

Visible hardware-state categories include:

- RX adaptation state: attenuation, VGA, CTLE, DFE tap values, DFE tap offsets, IQ adaptation, reference-error measurements, adaptation-done flags, and raw adaptation-control words.
- RX calibration state: VGEN/reference/DFE/AFE offsets, DCC full/half data/bypass/phase codes, IQ calibration min/max/reset/adjust values, calibration bank selection, and calibration completion.
- RX signal and CDR state: signal-detect enable masks, LF/HF filter counts, signal-detect override values, CDR detector enable, PPM monitor mode, adaptation disable, and CDR recovery time.
- TX calibration and power state: MPLLA/MPLLB DCC banks, TX DCC code registers, TX P-state power bitmaps, power-up timing fields, TX DCC IDAC offsets, and TX DCC FSM status.
- Lane and ASIC interface state: lane loopback controls, lane transceiver mode, TX request/reset/data-enable/rate/width/P-state overrides, ASIC input/output status, TX acknowledge, RX-detect result, calibration status, flyover, beacon, boost, and equalization cursor values.
- Analog transfer state: TX analog clock/reset/data/refgen/vboost/loopback/status controls, analog DCC calibration controls, termination-code overrides, equalization leg pull direction/enable fields, and analog test/control bits.

Because these macros are field metadata, a wrong mask or shift can alter only the affected bitfield in source code but can have broad hardware effects when the affected register is written.

## Dependencies

- The matching register-offset header for this ASIC is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`; this chunk supplies field layout, not register addresses.
- Consumers are AMD display/DCN register helpers and register-list macros that rely on token-pasted names ending in `__SHIFT` and `_MASK`.
- The field names depend on the generated ASIC register database for C20 PHY CR4, including `RAWLANEAON2`, `RAWLANEAON3`, and generic `LANEX` register blocks.
- Hardware behavior is external to this header. Meanings such as "startup", "adapt", "cal done", "P-state", "LBERT", "DCC", "CDR", and "ASIC in/out" are interpreted by the PHY hardware and the driver code that sequences it.
- Reserved-field masks are part of the dependency contract: update helpers must preserve or intentionally handle reserved bits according to the surrounding register-write conventions.

## Risks And Invariants

- Macro names are an ABI-like compile-time contract for token-pasting register tables. Renaming or changing suffix structure can break builds even if values are unchanged.
- Each field's shift and mask must agree. A stale shift with a new mask, or vice versa, can write the wrong bits while still compiling cleanly.
- Repeated banked blocks must stay aligned. TX MPLLA/MPLLB bank 0-3, RX DCC bank 0-3, RX adaptation bank 0-1, and P-state `P0`/`P0S`/`P1`/`P2` blocks have highly similar shapes; copy-generation errors may be hard to notice manually.
- Many fields use full-width `0xFFFFL` or byte-split `0x00FFL`/`0xFF00L` masks. Consumers must still know whether values are signed, unsigned, encoded, sticky, self-clearing, or read-only; this header does not encode access semantics.
- Reserved masks are visible but do not state reset values. Blind writes using only these macros can damage reserved bits if callers fail to read-modify-write where required.
- The chunk begins and ends mid-register. Local validators must not treat the first visible `DIG_RX_ADPT_CTL_17__VAL__SHIFT` or final `CREG02__TX_ANA_ATB_VCM__SHIFT` as standalone completeness failures without checking neighboring chunks.
- Hardware-sensitive fields include power sequencing, resets, loopback, analog overrides, DCC calibration, CDR detection, and TX/RX disable bits. Incorrect values can cause link bring-up failures, unstable signal detection, failed training, or display PHY hangs.

## Unresolved Cross-Chunk References

- Lines before 214765 contain the start of `C20_PHY_CR4_RAWLANEAON2_DIG_RX_ADPT_CTL_17` and earlier `RAWLANEAON2` RX adaptation/calibration fields. The complete RAWLANEAON2 block cannot be verified from this chunk alone.
- Lines after 217217 contain the rest of `C20_PHY_CR4_LANEX_DIG_ANA_XF_TX_ANA_CREG02`, including at least the mask for `TX_ANA_ATB_VCM`, plus later LANEX analog/register fields and the eventual end of the generated header.
- The matching offset macros for these registers are outside this file slice, so absolute MMIO addresses and base-index mapping cannot be resolved here.
- Runtime sequencing is outside this chunk. The code that decides when to program TX P-states, DCC calibration banks, CDR controls, RX adaptation banks, LBERT, analog overrides, and ASIC override inputs must be researched in DCN/PHY driver implementation files.
- Access type information is not visible. This chunk cannot distinguish read-only status fields from writeable control fields except by naming conventions such as `_OUT`, `_IN`, `_OVRD`, `_STATUS`, `_DONE`, and `_CTL`.
