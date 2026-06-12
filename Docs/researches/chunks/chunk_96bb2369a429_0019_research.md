# Chunk Research: chunk_96bb2369a429_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 44723-47413

## Scope and Role

This chunk is a generated AMD DCN 1.0 register field mask header slice. It contains preprocessor constants only: every visible hardware register field is represented by a `__SHIFT` macro, a `MASK` macro, or both. There are no C types, functions, storage definitions, inline helpers, or executable statements in this line range.

The range starts inside the tail of `DC_COMBOPHYTXREGS2_CMD_BUS_GLOBAL_FOR_TX_LANE3`, where only mask macros are visible, then covers multiple complete generated address blocks: COMBOPHY PLL instance 2, UNIPHY3 reserved controls, COMBOPHY common/TX/PLL instance 3, ZCAL, legacy VGA indexed registers, Azalia HDMI/DP audio endpoint metadata, audio descriptor and sink-info blocks, output/input CRC result registers, and the beginning of the Azalia F2 input endpoint block. The range ends mid-register after two shift macros for `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL5_ENABLE`.

## Visible APIs and Register Surfaces

The API surface is the macro namespace exported by this header to AMDGPU display code. Visible macro families include:

- `DC_COMBOPHYTXREGS2_*_LANE3` tail definitions for lane 3 global TX masks and RFU display registers `TX_DISP_RFU0_LANE3` through `TX_DISP_RFU12_LANE3`.
- `DC_COMBOPHYPLLREGS2_*` for PLL instance 2 frequency words, bandwidth controls, calibration controls, loop controls, regulator configuration, observe/debug selectors, DFT output, and PLL wrapper controls.
- `DCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED159`, each exposing a full 32-bit reserved payload field.
- `DC_COMBOPHYCMREGS3_*` for ComboPHY common instance 3 fuse fields, margin/de-emphasis nominal settings, lane power management, TX control, TMDP, lane reset controls, ZCAL code override, and common RFU registers.
- `DC_COMBOPHYTXREGS3_*_LANE0` through `...LANE3` for per-lane TX power, power-gate, ready status, margin/de-emphasis, link speed, gang mode, PCS clocking, PLL always-on, boost, binary RON offset, and RFU display fields.
- `DC_COMBOPHYPLLREGS3_*`, structurally parallel to the PLL instance 2 block, for PLL instance 3.
- `ZCAL_MACRO_CNTL_RESERVED0` through `...RESERVED4`, plus `COMP_EN_CTL`, `COMP_EN_DFX`, and `ZCAL_FUSES`, exposing impedance/compensation enable, DFX bypass, fuse, override, and calibration state fields.
- Legacy VGA indexed register masks for sequencer (`SEQ00`-`SEQ04`), CRT controller (`CRT00`-`CRT22` subset), graphics controller (`GRA00`-`GRA08`), and attribute controller (`ATTR00`-`ATTR14` subset).
- `AZALIA_F2_CODEC_*` output endpoint converter/pin-control metadata, including converter format, stream/channel IDs, digital converter flags, stripe/ramp/GTC fields, widget capability parameters, supported rates, stream formats, pin sense/configuration defaults, speaker and channel allocation, audio descriptors, multichannel/HBR controls, channel status override words, LPIB snapshot state, coding/format change flags, wireless display ID, keepalive, and pin capabilities.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` with SAD-style format/channel/rate/bitrate fields.
- Sink info fields for manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- Azalia input/output CRC result fields: `AZALIA_INPUT_CRC0_CHANNEL0` through `CHANNEL7`, `AZALIA_INPUT_CRC1_CHANNEL0` through `CHANNEL7`, `AZALIA_CRC0_CHANNEL0` through `CHANNEL7`, and `AZALIA_CRC1_CHANNEL0` through `CHANNEL7`.
- `AZALIA_F2_CODEC_INPUT_*` input endpoint converter and pin-control fields through the beginning of `MULTICHANNEL5_ENABLE`.

## Control Flow

There is no local control flow. The file contributes compile-time constants that external driver code includes and uses when composing or decoding memory-mapped register values.

Runtime behavior is indirect: call sites choose a register address from companion generated address headers, then use the `__SHIFT` and `MASK` macros in this header to pack fields into a 32-bit value, preserve unrelated bits during read-modify-write operations, or extract hardware status. Sequencing for PHY bring-up, PLL programming, VGA compatibility, ZCAL calibration, audio endpoint setup, CRC capture, or unsolicited Azalia status reporting is not encoded in this chunk.

## State and Data Model

All represented state is hardware register state. The chunk itself creates no RAM-backed variables and has no initialization side effects.

Each `__SHIFT` value is the least-significant bit position for a field. Each `MASK` value identifies the occupied bit range in a 32-bit register word. Full-register payloads use masks such as `0xFFFFFFFFL`; many single-bit controls use one-bit masks; wider fields encode counters, IDs, rates, capabilities, fuse values, PLL coefficients, descriptor bytes, and channel-status words.

Important visible hardware state groups are:

- PHY state: COMBOPHY TX power/readiness, link speed, lane resets, power gating, boost, margin/de-emphasis, RFU payloads, PLL frequency control words, fractional/SSC enable, calibration, loop/observe/debug settings, regulator controls, and PLL wrapper controls.
- Calibration state: ZCAL compensation enable, calibration wait, no-comparison modes, debug/DFX controls, fuse-derived ZCAL values, and override enable/value fields.
- Display compatibility state: VGA sequencer, CRT, graphics, and attribute controller bit layouts for legacy indexed register emulation or access.
- Audio state: Azalia converter stream format, channel mapping, digital audio flags, pin sense/configuration, speaker/channel allocation, multichannel/HBR controls, channel status overrides, audio descriptor tables, sink identification, LPIB snapshot/timer state, keepalive, wireless-display identification, and CRC result storage.

The COMBOPHY instance 3 TX fields are repeated for lanes 0-3 with the same field structure. PLL instance 2 and PLL instance 3 are also structurally parallel. This mirroring is part of the generated naming contract relied on by register table code.

## Dependencies

The visible lines have no direct C dependencies beyond the preprocessor. Their practical dependencies are generated-header contracts:

- Macro names must match register offset definitions in companion DCN 1.0 address headers.
- AMDGPU display helpers elsewhere depend on these exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names when using generated register-access tables or `REG_GET`/`REG_UPDATE` style macros.
- Numeric values depend on the ASIC register database for DCN 1.0. This chunk does not provide access permissions, reset values, enumerated meanings, or register offsets.
- Conceptual dependencies include DisplayPort/HDMI PHY programming, PLL/link-clock rules, VGA register semantics, Azalia/HDA codec verbs and widget capabilities, HDMI/DP audio descriptors, channel status bits, and CRC result interpretation.

## Risks and Invariants

- This is hardware ABI metadata. A one-bit error in a shift or mask can silently program the wrong hardware field or read a wrong status bit.
- `__SHIFT` and `MASK` pairs must remain consistent. For example, a field shifted to bit 16 must have a mask covering the same field width starting at bit 16.
- Generated macro names are API. Renaming a macro can break consumers even when the numeric value is unchanged.
- Mirrored blocks should stay structurally parallel unless the ASIC database intentionally differs. Relevant mirrored groups in this chunk include PLLREGS2/PLLREGS3, COMBOPHYTXREGS3 lane 0-3, repeated RFU full-word registers, Azalia channel CRC registers, and multichannel enable fields.
- Reserved/RFU fields are exposed as masks but should not be inferred to be safe software controls. They may be read-only, write-ignored, fuse/debug-only, or require undocumented sequencing.
- PHY and PLL controls are hardware-sensitive. Incorrect writes to power, reset, boost, fractional-N, SSC, calibration, loop, regulator, or wrapper fields can destabilize display link bring-up.
- Azalia control/status fields mix capabilities, configuration, status, and snapshot/CRC values. External users must preserve documented read-only and write-one-to-clear behavior, which is not visible in this `_sh_mask` slice.
- The chunk contains partial register groups at both ends, so validating field completeness or duplicate/missing masks requires neighboring chunks.

## Unresolved Cross-Chunk References

- `DC_COMBOPHYTXREGS2_CMD_BUS_GLOBAL_FOR_TX_LANE3` begins before line 44723. This chunk only includes its final mask definitions, not the earlier shift definitions or first masks.
- The surrounding `dce_dc_combophy_dc_combophytxregs2_dispdec` address block begins before this range, along with lane 2 and most lane 3 TX controls.
- `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL5_ENABLE` continues after line 47413 with at least its remaining `CHANNEL_ID` shift and matching masks.
- Later input endpoint fields after `MULTICHANNEL5_ENABLE`, such as likely remaining odd multichannel controls, LPIB/input status, infoframe, and channel-status blocks, are outside this chunk.
- Register offsets, access modes, reset values, enumerated field values, and legal programming sequences are not present here; they must be resolved from companion generated headers, hardware documentation, and AMDGPU call sites.
