# Chunk Research: chunk_1cb2a3ce5789_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 46870-49443

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header slice. It contains C preprocessor constants only: every hardware register field is represented by a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, structs, control statements, or storage definitions in this range.

The range starts inside the tail of the DSC4 compressor block, covers the DSC5 compressor and perfmon blocks, the DMCUB controller register fields, MCIF writeback instance 2, DCHVM and legacy VGA indexed registers, and a large Azalia HDMI/DP audio endpoint section. It ends inside the Azalia input CRC0 result channel list.

## APIs And Data Defined

- The exported API surface is the macro namespace in this header. Consumers include this file together with the corresponding offset header, then use the generated masks and shifts to compose or decode MMIO register values.
- The chunk contains 2,123 `#define` lines for 404 visible register names.
- The first visible register data belongs to `DSCC4_DSCC_RATE_CONTROL_BUFFER0_MAX_FULLNESS_LEVEL` and following DSCC4 fullness/debug fields; the chunk boundary omits earlier DSCC4 context.
- The DSC5 groups define fields for `DSC_TOP5`, `DSCCIF5`, and `DSCC5`: clock/debug enable bits, input interface underflow status, input pixel format, picture size, slice layout, DSC PPS fields, rate-control buffer thresholds, error counters, memory power control, and debug bus rotation.
- `DC_PERFMON23` and `DC_PERFMON24` define performance counter control, state, interrupt, current value, high/low readback, run-enable, count-off, and counter selection fields for DSC4/DSC5 perfmon address blocks.
- The `DMCUB_*` group defines memory-region offsets and tops, region-3 cache-window base/top/offset fields, interrupt enable/ack/status/type fields, external interrupt metadata, fetch/write fault addresses, security/memory control, inbox/outbox base/size/pointers, timers, scratch registers, enable/reset/light-sleep controls, GPINT data, wake interrupt, memory power, current timer, and processor ID fields.
- `MCIF_WB2_*` defines writeback buffer manager fields for enable/locking/interrupts, current and next buffer status, luma/chroma pitch, per-buffer status and status2 fields for four buffers, buffer addresses and offsets, VCE control, p-state/watermark/QoS controls, clock gating, warm-up/self-refresh, luma/chroma sizes, high address bits, and per-buffer resolutions.
- `DCHVM_*` exposes basic host-VM control, clock, memory, RIOMMU control, and RIOMMU status masks.
- Legacy VGA register groups `SEQxx`, `CRTxx`, `GRAxx`, and `ATTRxx` define indexed VGA sequencer, CRT controller, graphics controller, and attribute controller bitfields.
- The `AZALIA_F2_*` and related audio groups define converter format, stream/channel IDs, digital converter status and channel-status override fields, widget and pin capabilities, speaker/channel allocation, audio descriptors, multichannel enables, HBR, lipsync, sink-info access, LPIB snapshots, format-change reporting, remote keepalive, descriptor tables, sink manufacturer/product/description/port ID fields, and input CRC0 channel results.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is created by code outside this header that reads or writes DCN, DMCUB, MCIF writeback, VGA, or Azalia registers through DRM register accessor macros.

The field definitions imply typical external flows:

- DSC programming code sets DSC top clocks, input interface parameters, DSCC PPS registers, slice geometry, rate-control thresholds, and interrupt enables, then polls double-buffer update and overflow/underflow status fields.
- Perfmon code selects events and counter modes, starts or stops counters, reads low/high value fields, and acknowledges counter interrupts.
- DMCUB initialization/configuration code programs protected memory windows, enables interrupts, exchanges commands through inbox/outbox pointers, handles GPINT and timer interrupts, and clears security/fault status.
- Writeback code configures buffer addresses, dimensions, pitches, buffer manager state, watermarks, QoS, and p-state behavior, then reads buffer status/error fields.
- Audio code programs Azalia converter format/channel status and reads sink capability, descriptor, LPIB, format-change, and CRC fields.

## State And Data Effects

- The macros themselves do not allocate storage or mutate state.
- When used by callers, these constants target hardware-visible state: display stream compression registers, DMCUB firmware interface state, writeback buffer manager state, VGA compatibility registers, and HDMI/DP audio codec endpoint state.
- Several fields represent status or latch/ack behavior, including DSC underflow/overflow bits, perfmon interrupt status/ack bits, DMCUB interrupt ack/status/type bits, DMCUB fault clear bits, MCIF writeback interrupt/error bits, Azalia format-change fields, and input CRC readback fields.
- Some registers are split across low/high or low/right companion fields. Examples include DMCUB region offsets plus `_OFFSET_HIGH`, writeback address low/high fields, perfmon low/high value fields, and MCIF current-line low/right fields.
- The correctness invariant is positional and semantic, not algorithmic: each mask must match its shift and the hardware register specification used by the corresponding offset macros.

## Dependencies

- This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`, which supplies the register addresses for the field names defined here.
- Callers usually consume these names through generated AMD display register tables and helper macros that combine `reg`, `mask`, and `shift` entries.
- The register block names depend on the DCN 2.1 ASIC register map: `dce_dc_dsc*_dispdec_*`, `dce_dc_dmu_dmcub_dispdec`, `dce_dc_mmhubbub_mcif_wb2_dispdec`, `dce_dc_dchvm_hvm_dispdec`, VGA indexed blocks, and Azalia endpoint/controller blocks.
- Azalia converter-format field encodings have related enum definitions elsewhere, for example in `sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h`; this chunk only defines bit placement, not enumerated meanings.
- Hardware programming order, volatile MMIO access, locking, polling, and interrupt handling are all outside this file.

## Risks And Invariants

- The chunk is not a syntactically meaningful standalone header segment. It begins after the shift definition/comment for `DSCC4_DSCC_RATE_CONTROL_BUFFER0_MAX_FULLNESS_LEVEL` and ends before the remaining `AZALIA_INPUT_CRC0_CHANNEL6/7` and subsequent CRC1 definitions.
- Generated register headers are fragile under manual edits. A one-bit mask or shift error can silently misprogram hardware registers.
- Many field names are repeated by instance number, such as `DSCC4` versus `DSCC5`, `DC_PERFMON23` versus `DC_PERFMON24`, and writeback buffers 1 through 4. Copy/paste or generator drift across instances would be hard to detect from this chunk alone.
- Several fields use full-width `0xFFFFFFFFL` masks while others use narrow high-bit masks such as `0x80000000L`; consumers must treat these as unsigned register fields despite the `L` suffix.
- Status and ack fields sharing a register can require write-one-to-clear or hardware-specific read/modify/write behavior. The mask header does not encode those side effects.
- DMCUB and MCIF address fields split address bits across low/high or shifted fields. Consumers must preserve alignment assumptions, for example region offsets shifted by 8 bits and top-address enable bits at bit 31.
- VGA and Azalia compatibility registers have externally specified encodings; the mask values alone do not validate whether a programmed value is legal.

## Unresolved Cross-Chunk References

- The immediately preceding DSCC4 register definitions are outside this chunk, including the start of the rate-buffer/rate-control sequence.
- The remaining Azalia input CRC0 channels and the following CRC1 result block continue after line 49443.
- The corresponding register address definitions in `dcn_2_1_0_offset.h` are outside the requested range.
- The generated register table macros that bind these masks/shifts into driver structs are outside this chunk.
- Actual register access sites, synchronization rules, interrupt service paths, DMCUB firmware protocols, DSC PPS programming logic, and writeback/audio validation are all in other driver source files.
- The generator or source specification used to produce this header is not visible in this range, so field correctness can only be checked against adjacent generated headers or vendor register documentation.
