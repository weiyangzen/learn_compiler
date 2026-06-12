# Chunk Research: chunk_12cd708d8abb_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 27147-29730

## Scope

This chunk is part of a generated AMD DCN 3.0.3 ASIC register field header. It contributes C preprocessor macro definitions for bit shifts and masks only; there are no functions, structs, enums, storage definitions, or executable control-flow statements in this range.

The chunk contains 2,060 visible `#define` entries. Each register field is usually exported as a pair:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit offset.
- `<REGISTER>__<FIELD>_MASK`, giving the field mask in the raw register value.

The visible address blocks cover HDA/Azalia controller, endpoint, input endpoint, root codec, stream latency, and legacy VGA indexed-register fields.

## APIs And Macro Surface

The API surface is the macro namespace consumed by AMDGPU display/audio code through normal C include expansion. Important groups visible in this chunk include:

- HDA RIRB and immediate-command registers: `RESPONSE_INTERRUPT_COUNT`, `RIRB_CONTROL`, `RIRB_STATUS`, `RIRB_SIZE`, `IMMEDIATE_COMMAND_OUTPUT_INTERFACE*`, `IMMEDIATE_RESPONSE_INPUT_INTERFACE`, `IMMEDIATE_COMMAND_STATUS`, DMA position buffer base address fields, and wall clock alias fields.
- Endpoint immediate command aliases under `dce_dc_hda_azendpoint_azdec` and `dce_dc_hda_azinputendpoint_azdec`, using `AZENDPOINT_IMMEDIATE_COMMAND_*` macros.
- Legacy VGA indexed registers:
  - sequencer block `SEQ00` through `SEQ04`;
  - CRT controller block `CRT00`, `CRT01`, `CRT02`, `CRT03`, `CRT04`, `CRT05`, `CRT06`, `CRT07`, `CRT08`, `CRT09`, `CRT0A`, `CRT0B`, `CRT0C`, `CRT0D`, `CRT0E`, `CRT0F`, `CRT10`, `CRT11`, `CRT12`, `CRT13`, `CRT14`, `CRT15`, `CRT16`, `CRT17`, `CRT18`, `CRT1E`, `CRT1F`, and `CRT22`;
  - graphics controller block `GRA00` through `GRA08`;
  - attribute controller block `ATTR00` through `ATTR14`.
- F2 output codec endpoint macros under `azendpoint_f2codecind`, including converter format, stream/channel IDs, digital converter flags, GTC embedding, audio widget capabilities, pin capabilities, configuration defaults, speaker/channel allocation, descriptors, multichannel controls, channel-status override fields, LPIB snapshots, format-change status, wireless display identification, remote keepalive, and connection-list length.
- Descriptor and sink-info indexed blocks under `azendpoint_descriptorind` and `azendpoint_sinkinfoind`, including `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, manufacturer/product IDs, port IDs, and sink description bytes `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- Azalia CRC result blocks for input and output CRC channels: `AZALIA_INPUT_CRC0_CHANNEL0..7`, `AZALIA_INPUT_CRC1_CHANNEL0..7`, `AZALIA_CRC0_CHANNEL0..7`, and `AZALIA_CRC1_CHANNEL0..7`.
- F2 input codec endpoint macros under `azinputendpoint_f2codecind`, mirroring converter/pin capabilities and adding input-specific controls such as `IN_ENABLE`, `PRESENCE_DETECT`, input multichannel enables, `INPUT_STATUS_CONTROL`, infoframe fields, and channel status low/high words.
- Root F2 codec macros under `azroot_f2codecind`, including vendor/device ID, revision, subordinate node count, power state, subsystem ID bytes, converter synchronization, function reset, function group type, supported rates/formats, and power-state capability bits.
- Repeated stream telemetry blocks `AZF0STREAM0` through `AZF0STREAM15`, each defining FIFO size capability fields, latency counter reset, worst-case latency count, cumulative latency count, and cumulative request count.
- Endpoint instance macros for `AZF0ENDPOINT0` and the beginning of `AZF0ENDPOINT1`. Endpoint 0 is largely complete in this chunk and covers converter, pin, sink, multichannel, channel-status, LPIB, coding, format-change, remote keepalive, and audio enable/interrupt status fields. Endpoint 1 starts at line 29495 and is visible through the first three shift definitions for audio descriptor 7.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. A driver source includes this header, directly or through other AMDGPU register headers.
2. Register accessor macros or helper functions use the exported `__SHIFT` and `_MASK` constants to compose, extract, or update hardware register fields.
3. The actual read/modify/write ordering, polling, interrupt handling, and validation happen outside this header.

Because this file only declares constants, any behavioral sequencing inferred from names such as `RIRB_DMA_ENABLE`, `CODEC_RESET`, `AUDIO_ENABLED`, `FORMAT_CHANGED`, or `LPIB_SNAPSHOT_LOCK` belongs to the consuming driver code and the hardware spec, not to executable code in this chunk.

## State Model

No C state is allocated here. The state represented by the macro names is hardware state:

- HDA command/response state: RIRB control/status, immediate command busy/result-valid bits, DMA position buffer base address, and wall clock alias.
- VGA state: sequencer reset/mode fields, CRTC timing/cursor/display-start fields, graphics controller read/write mode fields, and attribute palette/mode fields.
- Azalia codec/endpoint state: converter stream format, digital converter status flags, audio widget capabilities, pin capabilities, unsolicited response controls, pin sense, sink identity/description, multichannel routing, IEC 60958 channel status overrides, LPIB snapshots, coding type, format changes, remote keepalive, and audio enable/interrupt status.
- Stream telemetry state: per-stream FIFO size limits and latency/request counters for streams 0-15.

The macros encode expected field widths through masks, including full 32-bit fields (`0xFFFFFFFFL`), byte fields (`0x000000FFL`), packed byte groups, one-bit flags, and multi-bit packed capability fields.

## Dependencies

This chunk depends on the rest of the same generated header for:

- the include guard opened near the top of the file;
- adjacent definitions for registers whose fields cross chunk boundaries;
- subsequent endpoint instances and tail definitions after line 29730.

Consumers depend on companion address headers that define register offsets for the same register names. This `_sh_mask.h` file provides field positions and masks, not addresses. In AMDGPU DCN code these constants are typically paired with generated register-offset headers and local register helper macros that apply masks/shifts during MMIO access.

No external library, kernel subsystem, or local helper is invoked directly in this chunk.

## Risks

- The file is generated-style and very wide; hand edits can easily desynchronize masks from hardware offsets or from companion register-address headers.
- Many blocks are repetitive across endpoint and stream instances. Copy/paste or generation errors may produce one endpoint with a mismatched field layout while adjacent endpoints look correct.
- Masks use `L`-suffixed constants, including values such as `0x80000000L` and `0xFFFFFFFFL`. On normal supported kernel targets this is expected, but consumers should avoid signed assumptions when shifting or comparing these values.
- Several macros describe control bits with hardware side effects when written by consumers, such as resets, interrupt controls, DMA enable, snapshot locks, audio enable/disable interrupts, unsolicited response force, and format-change acknowledgements. This header cannot enforce ordering or read/write semantics.
- The chunk starts and ends mid-definition group, so local-only analysis is incomplete for `RESPONSE_INTERRUPT_COUNT` at the start and `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR7` at the end.

## Unresolved Cross-Chunk References

- Line 27147 contains `RESPONSE_INTERRUPT_COUNT__N_RESPONSE_INTERRUPT_COUNT_MASK`; its matching `__SHIFT` appears immediately before this chunk at line 27146.
- The initial RIRB area follows earlier RIRB base-address and write-pointer definitions before line 27147, so the complete RIRB register family spans the previous chunk.
- Line 29730 stops after `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR7__DESCRIPTOR_BYTE_2__SHIFT`; its matching masks and later endpoint 1 descriptors continue after this chunk.
- Endpoint families are only partially visible here. `AZF0ENDPOINT0` begins without an explicit `addressBlock` marker in this range, implying its marker or prior context is in an earlier chunk, while `AZF0ENDPOINT1` continues into the next chunk. Later endpoint instances visible in nearby file context are outside this chunk.
- Semantic users of these macros, including register accessors, interrupt handlers, audio setup paths, and display/audio integration code, are not present in this header chunk and must be researched in consuming source files.
