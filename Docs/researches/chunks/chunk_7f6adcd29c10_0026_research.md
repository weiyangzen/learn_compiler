# Chunk Research: chunk_7f6adcd29c10_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 61646-64274

## Scope

This chunk is a generated AMD DCN 3.0 register shift/mask header slice. It contains only C preprocessor `#define` constants and register-name comments; it has no functions, declarations, structs, or executable statements.

The range begins in the middle of the `ABM2_DC_ABM1_HGLS_REG_READ_PROGRESS` macro group and then covers complete register-field macro groups for ABM3, ABM4, ABM5, HDA/Azalia controller and codec blocks, legacy VGA indexed blocks, and the start of AZF0 stream latency macros. The range contains 2,088 `#define` lines spanning about 485 register macro groups.

## APIs And Data Defined

- The public surface is a set of preprocessor names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These constants are consumed by register access helpers elsewhere in the AMDGPU/DC codebase to pack, extract, and update hardware register bitfields.
- ABM coverage includes the tail of `ABM2_DC_ABM1_*` and full repeated `ABM3_*`, `ABM4_*`, and `ABM5_*` groups for adaptive backlight management:
  - PWM level fields such as ambient light level, user level, target/current ABM level, final duty cycle, and minimum duty cycle.
  - PWM control fields for ABM enablement, ambient-level use, automatic current-level updates, final duty-cycle calculation, update sample rates, and group register locks.
  - DC ABM control fields for IPCSC coefficient selection, ACE offset/slope and threshold programming, ACE lock/update state, HGLS read progress, HG/LS luma statistics, sample-rate counters, histogram bin shift flags/indexes, histogram result registers 1-24, and BL master lock.
- HDA/Azalia controller coverage includes CORB/RIRB pointers, base addresses, control/status/size fields, immediate command/response interfaces, DMA position buffer base addresses, and wall-clock alias fields.
- HDA endpoint coverage includes immediate command output/input interface data and index fields.
- VGA indexed coverage includes sequencer (`SEQ00`-`SEQ04`), CRT controller (`CRT00`-`CRT18`, `CRT1E`, `CRT1F`, `CRT22`), graphics controller (`GRA00`-`GRA08`), and attribute controller (`ATTR00`-`ATTR14`) shift/mask definitions.
- Azalia codec endpoint coverage includes output converter format/stream/channel controls, digital converter controls, stripe/ramp/GTC controls, audio widget capabilities, supported rates/formats, pin widget controls, unsolicited response, pin sense, default configuration bytes, speaker/channel allocation, audio descriptors, multichannel enablement, lipsync/HBR, sink info access, channel status override fields, LPIB snapshots, coding/format-change status, wireless-display identification, remote keepalive, and pin capabilities.
- Descriptor/sink-info indexed blocks define fields for `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- Azalia CRC result blocks define full-width CRC result masks for input CRC0/CRC1 and output CRC0/CRC1 channels 0-7.
- Azalia input endpoint coverage mirrors the output codec surface for input converter and input pin controls, including input status and infoframe fields.
- Root/function codec coverage includes vendor/device ID, revision ID, subordinate node count, function power state, subsystem ID bytes, converter synchronization, reset, group type, supported size/rates, stream formats, and power-state capability fields.
- The final visible block starts `azf0stream0_streamind`, defining FIFO size control, latency-counter reset, and the first line of worst-case latency count.

## Control Flow

There is no direct control flow in this header range. Runtime control flow appears only in code that includes this header and chooses which register fields to read or write.

The implied flow for consumers is conventional AMD register-field manipulation:

- Select a register macro group for an instantiated hardware block, such as ABM3/4/5 or an Azalia endpoint.
- Use the `__SHIFT` constant to position a field value and the matching `_MASK` constant to isolate or clear the field in a 32-bit register value.
- For status registers, read a register and extract fields such as read-in-progress, missed-frame, update-pending, input activity, infoframe valid, CRC value, or latency counts.
- For control registers, write fields such as ABM enable bits, lock bits, sample-rate counters, CORB/RIRB control bits, immediate-command status, codec reset, power-state set, stream ID, channel ID, mute/enable bits, and unsolicited-response enables.

## State And Data Effects

- This chunk itself has no storage and mutates no software state.
- The constants describe hardware state encoded in memory-mapped or indexed registers. Writes made by consumers may affect display backlight behavior, ABM histogram/luma collection, audio command rings, codec pin/converter state, VGA compatibility registers, and audio stream latency accounting.
- Several macros represent lock or update-pending protocols, especially `*_GRP2_REG_LOCK`, `*_HGLS_REG_LOCK`, `*_ACE_LOCK`, and `*_DBUF_*_UPDATE_PENDING`; incorrect consumers can race hardware update timing even though the macros are passive.
- Full-width masks such as `0xFFFFFFFFL` identify whole-register data values, including histogram results, luma sums, CRC results, LPIB snapshots, descriptor data, sink description words, and IDs.

## Dependencies

- This file depends on the companion address-definition header for register offsets. The names here provide only field shifts and masks, not register addresses.
- Consumers generally depend on AMDGPU/DC register helper macros that combine register offsets with these field masks, such as generated `REG_GET`, `REG_SET`, `REG_UPDATE`, or related accessors in surrounding AMD display code.
- The ABM macro groups depend semantically on hardware instances `dce_dc_opp_abm3_dispdec`, `dce_dc_opp_abm4_dispdec`, and `dce_dc_opp_abm5_dispdec`, plus the already-open ABM2 group from the previous chunk.
- HDA/Azalia groups depend on AMD display audio hardware blocks: controller decode, endpoint decode, codec-function indexed space, descriptor indexed space, sink-info indexed space, CRC result indexed spaces, input endpoint codec space, root codec space, and stream indexed space.
- VGA groups depend on legacy VGA indexed register semantics, where the macro names describe fields inside indexed sequencer/CRT/graphics/attribute registers rather than ordinary C data.

## Risks And Invariants

- The chunk is not syntactically standalone. It starts after the first several `ABM2_DC_ABM1_HGLS_REG_READ_PROGRESS` definitions and ends before the `AZF0STREAM0_AZALIA_WORSTCASE_LATENCY_COUNT` mask plus later stream registers.
- Shift/mask pairs must stay synchronized. A wrong shift with a right mask, or vice versa, silently corrupts field extraction or write composition.
- Repeated ABM3, ABM4, and ABM5 groups are structurally almost identical but instance-prefixed. Mechanical edits must preserve the prefix-to-instance mapping and must not collapse them into aliases unless all consumers and generated register tables agree.
- Several fields share high bits for lock, clear, update-pending, and valid flags. In particular, bit 31 is frequently a lock, clear, valid, or EPSS-style flag depending on register context; generic bit handling would be unsafe.
- Status/clear registers encode write-one-to-clear style fields, such as missed-frame clear and CORB/RIRB status clear bits. Consumers must know hardware semantics before writing masks that look like ordinary status bits.
- HDA command ring fields include pointer reset and DMA base-address controls. Misprogramming these fields can break audio command transport, not just expose bad status.
- Codec pin/converter fields mix HDMI/DP audio concepts, including channel allocation, HBR, lipsync, sink descriptors, and infoframes. The masks are low-level encodings and do not validate that field combinations are protocol-correct.
- Legacy VGA register definitions can affect compatibility modes and display state if used on active hardware; the macros do not indicate safe sequencing or required indexing protocol.
- The `L` suffix on masks should be preserved. On unusual build targets, signedness and width assumptions around large masks such as `0x80000000L` depend on how the consuming macros cast values.

## Unresolved Cross-Chunk References

- The ABM2 address block and the beginning of `ABM2_DC_ABM1_HGLS_REG_READ_PROGRESS` are before line 61646.
- The complete `AZF0STREAM0_AZALIA_WORSTCASE_LATENCY_COUNT` group and subsequent AZF0 stream registers continue after line 64274.
- Register offset definitions for all macro groups are outside this chunk, likely in a companion `*_offset.h` generated header.
- The generated source or register database that produced these masks is not visible here, so field meanings are inferred from macro names and bit layouts.
- Runtime consumers that sequence ABM updates, HDA/Azalia command handling, codec pin programming, CRC reads, and VGA indexed accesses are outside this header slice.
- Hardware documentation needed to distinguish read-only, write-only, write-one-to-clear, lock-protected, and double-buffered fields is outside this chunk.
