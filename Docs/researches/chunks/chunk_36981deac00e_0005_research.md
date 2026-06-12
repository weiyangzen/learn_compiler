# Chunk Research: chunk_36981deac00e_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 10360-12781

## Scope

This chunk is a generated-style AMD DCN 4.2.0 register shift/mask header segment. It does not define executable code, functions, structs, or runtime control flow. Its API surface is a large set of C preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these field constants with register address macros from sibling offset/header files to read, write, and modify hardware registers in the AMDGPU display and audio stack.

The chunk starts inside the `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` definition and ends inside `DC_PERFMON1_PERFCOUNTER_STATE`, so both boundaries depend on neighboring chunks for complete register definitions.

## Address Blocks and Register Families

### HDA Azalia stream descriptors

Visible blocks:

- `dce_dc_hda_azstream1_azdec` partial, from line 10360
- `dce_dc_hda_azstream2_azdec`
- `dce_dc_hda_azstream3_azdec`
- `dce_dc_hda_azstream4_azdec`
- `dce_dc_hda_azstream5_azdec`
- `dce_dc_hda_azstream6_azdec`
- `dce_dc_hda_azstream7_azdec`

Each stream block exposes the same output stream descriptor fields:

- `CONTROL_AND_STATUS`: stream reset/run bits, interrupt enables, FIFO/descriptor error enables and status, stream number, stripe control, traffic priority, and FIFO ready status.
- `LINK_POSITION_IN_CURRENT_BUFFER` and alias: full-width link position fields.
- `CYCLIC_BUFFER_LENGTH`: full 32-bit cyclic buffer size.
- `LAST_VALID_INDEX`: low 8-bit BDL last-valid-index field.
- `FIFO_SIZE`: low 16-bit FIFO size field.
- `FORMAT`: number of channels, bits per sample, sample divisor, sample multiple, and base rate.
- `BDL_POINTER_LOWER_BASE_ADDRESS`: lower base address split between unimplemented low 7 bits and implemented address bits `[31:7]`.
- `BDL_POINTER_UPPER_BASE_ADDRESS`: full 32-bit upper base address.

These constants are the hardware contract for configuring HD Audio output DMA streams attached to display audio.

### DCCG display clock generator

Block: `dce_dc_dccg_dccg_dispdec`.

This is the largest complete section in the chunk and covers display clock, PHY clock, DTO, gating, reset, VSYNC, and status registers. Major groups include:

- PHY PLL pixel clock resync controls for PHY A-E.
- DisplayPort DTO and stream clock controls, including `DP_DTO_DBUF_EN`, `DP_DTO{0..3}_PHASE`, and `DP_DTO{0..3}_MODULO`.
- DP reference clock, DISPCLK, SOCCLK, SYMCLK, DPPCLK, DSCCLK, DTBCLK, DPIA, HDMI stream/character clock, and CGTT block controls.
- DCCG gate disable registers `DCCG_GATE_DISABLE_CNTL` through `DCCG_GATE_DISABLE_CNTL6`.
- DCCG soft reset controls and clock enable controls for SYMCLK A-E.
- Pixel-rate controls for OTG0-OTG3 and PHYPLL pixel-rate controls.
- Time-base dividers for microsecond and millisecond timing.
- Audio DTO source and phase/module controls.
- VSYNC latch values for OTG0-OTG5 and VSYNC counter/interrupt controls.
- Miscellaneous status and control registers such as `DCE_VERSION`, `DCCG_CAC_STATUS`, `DCCG_CAC_STATUS2`, `DCCG_PERFMON_CNTL`, `DCCG_PERFMON_CNTL2`, and `DCCG_TEST_CLK_SEL`.

This section is purely declarative but it is high risk because these fields govern display timing, clock gating, clock-source selection, divider/modulo programming, and reset behavior.

### DFS display clock dentist

Block: `dce_dc_dccg_dccg_dfs_dispdec`.

The visible register is `DENTIST_DISPCLK_CNTL`, which defines fields for DISPCLK dentist/divider programming and related change/request state. This block is separate from the main DCCG block and likely pairs with a distinct base index/address range in the offset header.

### Azalia codec root and function nodes

Block: `azroot_f2codecind`.

Visible root/function parameter and control registers include:

- Root codec vendor/device ID, revision ID, and subordinate node count.
- Function power state and subsystem ID response words.
- Converter synchronization and reset controls.
- Function parameters for subordinate node count, group type, supported size/rates, stream formats, and power states.

These constants describe HDA codec verb/response fields used for display audio enumeration and codec function control.

### Azalia output endpoint codec node

Block: `azendpoint_f2codecind`.

This section covers output converter and pin widget registers:

- Converter format, channel/stream ID, digital converter controls, stripe control, and ramp rate.
- Converter capabilities for widget capabilities, supported size/rates, and stream formats.
- Pin controls for connection list, widget control, unsolicited response, pin sense, default configuration dwords, speaker allocation, channel allocation, downmix, ACP index/data, audio descriptor index/data, multichannel enable groups, lipsync, HBR, sink info, multichannel mode, output status, LPIB snapshot/readback, coding type, format-changed status, wireless display identification, and remote keepalive.
- Codec channel-status override registers `AZALIA_F2_PIN_CONTROL_CODEC_CS_OVERRIDE_0` through `_8`.
- Pin association and pin capability parameter registers.

This is metadata for HDMI/DP audio endpoint behavior and ELD/infoframe-style audio capabilities.

### Azalia input endpoint codec node

Block: `azinputendpoint_f2codecind`.

This mirrors part of the output endpoint surface for input-side converter and pin widgets:

- Input converter format, channel/stream ID, digital converter, and capability parameter fields.
- Input pin widget, unsolicited response, pin sense, default configuration, channel allocation, multichannel enable fields, HBR, LPIB snapshot/readback, input status, infoframe, channel-status low/high, and capability parameters.

The input endpoint section shares many field names with output endpoints but uses the `AZALIA_F2_CODEC_INPUT_*` prefix; callers must not mix these prefixes when composing register operations.

### DC performance monitor 0 and 1

Blocks:

- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec`
- `dce_dc_dccg_dccg_dcperfmon1_dc_perfmon_dispdec` partial

`DC_PERFMON0` is complete in this chunk:

- `PERFCOUNTER_CNTL`: event select, counted-value select, increment mode, hardware control selection, run-enable mode, count-off behavior, restart, interrupt enable, off mask, active status, and counter control select.
- `PERFCOUNTER_CNTL2`: counted value type, hardware stop selectors, count-off select, and select field.
- `PERFCOUNTER_STATE`: state and state-select fields for counters 0-7.
- `PERFMON_CNTL` and `PERFMON_CNTL2`: perfmon state, report count, count-off interrupt enable/status/ack, clock enable, and run-enable start/stop selectors.
- `PERFMON_CVALUE_INT_MISC`: per-counter interrupt status/ack fields plus high counted-value bits.
- `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`: low/high value readout and read selector fields.

`DC_PERFMON1` begins in this chunk with `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, and most of `PERFCOUNTER_STATE`; the last two `PERFCOUNTER_STATE` masks and later `DC_PERFMON1` registers continue after line 12781.

## APIs and Dependencies

The only API exported by this chunk is macro-based register metadata. There are no callable APIs or type definitions.

Direct dependencies are implicit:

- Register address macros, usually named `mm<REGISTER>` and `<REGISTER>_BASE_IDX`, must come from the matching DCN 4.2.0 offset/header files.
- AMDGPU register access helpers use these masks and shifts to compose values. Typical usage patterns in AMD display code are field extraction, field insertion, and read-modify-write sequences.
- Hardware sequencing depends on the AMD display core and audio driver code choosing the right register block instance and using these constants with matching register addresses.

Because this is a generated hardware header, the masks and shifts are not self-validating. The correctness source is the ASIC register specification or the generator inputs that produced this file.

## Control Flow and State

There is no C control flow in this chunk. Runtime control flow appears only in downstream consumers that:

1. Select a register address for a stream, clock, codec, or perfmon block.
2. Use a `__SHIFT` constant to align a field value.
3. Use a `_MASK` constant to clear, set, or extract the field.
4. Write the resulting register value to hardware or interpret a hardware readback.

The state represented here is hardware register state:

- HDA stream run/reset, buffer descriptors, stream format, FIFO/error/interrupt state.
- Display clock generator state including gating, reset, DTO phase/modulo, pixel-rate selection, and VSYNC counters.
- Azalia codec/root/endpoint state and advertised audio capabilities.
- Performance counter configuration, status, interrupt state, and counter values.

## Risks

- The chunk starts mid-register. Lines 10353-10359, outside this chunk, define several `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` shifts that are required for a complete view of that register.
- The chunk ends mid-register. Lines 12782-12783, outside this chunk, complete the `DC_PERFMON1_PERFCOUNTER_STATE` masks; later `DC_PERFMON1` perfmon control/value registers also continue after this range.
- Many fields are repeated across stream instances and endpoint variants. Copying one prefix into another register operation would compile but target the wrong hardware field contract.
- Address and mask headers must match the same ASIC generation. Pairing this DCN 4.2.0 mask header with older DCE/DCN offset definitions can silently produce invalid register programming.
- Several registers control clocks, resets, and gating. Incorrect field values can cause display timing failures, audio loss, stuck clocks, or hardware hangs.
- Interrupt status/ack fields for HDA stream and perfmon registers require correct write semantics from downstream code; the header names do not encode whether a status bit is write-one-to-clear or read-only.
- Full-width masks such as `0xFFFFFFFFL` rely on consumers using unsigned-width-safe operations. Signed `long` width differences are usually tolerated in kernel macros but remain a portability concern outside the kernel context.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the start of `dce_dc_hda_azstream1_azdec`, including the address-block comment and first `CONTROL_AND_STATUS` shift fields.
- Earlier chunks likely contain `AZSTREAM0_0` and the full pattern used by `AZSTREAM1_0` through `AZSTREAM7_0`.
- The following chunk is needed for the completion of `DC_PERFMON1_PERFCOUNTER_STATE` and the remaining `DC_PERFMON1_PERFMON_*` registers.
- Offset/address definitions for all registers are outside this `_sh_mask.h` chunk and must be correlated before tracing actual register accesses.
- Downstream consumers in AMD display/audio code are outside this chunk; this report cannot confirm which of these fields are actively used versus generated but unused.
