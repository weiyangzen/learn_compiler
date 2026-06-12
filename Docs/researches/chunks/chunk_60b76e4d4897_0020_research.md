# Chunk Research: chunk_60b76e4d4897_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 47414-49861

## Scope

This chunk is a generated-style AMD DCN 1.0 register bitfield header slice. It contains only preprocessor constants: each hardware register field is exported as a `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` macro pair. There are no C functions, structs, static objects, executable statements, or local include directives in this line range.

The visible range covers display audio/Azalia register definitions:

- The tail of `AZALIA_F2_CODEC_INPUT_PIN_*` definitions from multichannel pin controls through input status, infoframe, channel status, audio widget capabilities, and pin capabilities.
- `addressBlock: azroot_f2codecind`, covering root/function codec parameters and controls such as vendor/device ID, revision ID, node counts, power state, subsystem ID response bytes, converter synchronization, reset, supported rates, stream formats, and power states.
- `addressBlock: azf0stream0_streamind` through `azf0stream15_streamind`, defining identical FIFO and latency counter fields for streams 0 through 15.
- `addressBlock: azf0endpoint0_endpointind`, `azf0endpoint1_endpointind`, and `azf0endpoint2_endpointind`, each defining a complete endpoint audio converter/pin macro block.
- The beginning of `addressBlock: azf0endpoint3_endpointind`, from converter audio widget capability through `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` masks; this endpoint continues beyond the chunk.

## APIs And Exports

The public surface is the macro namespace consumed by DCN 1.0 display code and shared register helper macros. Important exported macro groups include:

- `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_*`: input-pin multichannel control, LPIB snapshot/control, input activity/status, channel layout, channel-status words, and infoframe fields. These expose bit locations for audio input pin state and HDMI/DP audio metadata.
- `AZALIA_F2_CODEC_ROOT_PARAMETER_*` and `AZALIA_F2_CODEC_FUNCTION_*`: codec root/function register fields. These include power-state request/actual bits, clock-stop capability, reset, subordinate node counts, function group type, supported size/rate fields, stream-format fields, and power-state support fields.
- `AZF0STREAM<N>_AZALIA_*` for `N = 0..15`: per-stream FIFO sizing and latency accounting fields. Each stream block exports `MIN_FIFO_SIZE`, `MAX_FIFO_SIZE`, `MAX_LATENCY_SUPPORT`, latency-counter reset, worst-case latency count, cumulative latency count, and cumulative request count.
- `AZF0ENDPOINT<N>_AZALIA_F0_CODEC_CONVERTER_*` for `N = 0..3` in this chunk, though endpoint 3 is partial. Converter fields include audio widget capabilities, converter format, channel/stream ID, digital converter flags, stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC delta min/max counters.
- `AZF0ENDPOINT<N>_AZALIA_F0_CODEC_PIN_*` for endpoints 0 through 2 and the first part of endpoint 3. Pin fields include audio widget capabilities, pin capabilities, unsolicited response setup, pin sense, widget output enable, speaker/channel allocation, audio descriptors 0 through 13, multichannel enables, lip-sync response, HBR response, sink info, hot-plug control, configuration default, channel-status override bytes, LPIB snapshots, coding type, format-change status, wireless display identification, remote keepalive, audio enable status, and audio interrupt-status fields.

The file-level API contract is numeric and compile-time only: downstream code uses these masks and shifts to compose values, extract fields from MMIO reads, or populate register description tables. The macros do not enforce types, ranges, or register access ordering.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declaration order, grouped by generated comments naming hardware address blocks and registers. Consumers supply runtime control flow elsewhere by including this header and passing the macro values to register read/write helpers.

The logical hardware flow implied by the macro groups is:

1. Root/function codec state identifies codec capabilities and power/reset state through `AZALIA_F2_CODEC_*` fields.
2. Stream blocks expose FIFO capacity and latency counters for each Azalia stream index.
3. Endpoint blocks describe per-display-audio endpoint capabilities and controls, from converter format/stream binding to pin capabilities, sink metadata, multichannel layout, LPIB snapshots, and interrupt status.

Because the line range is declarative, any sequencing requirements such as resetting counters before reading latency counts, locking LPIB snapshots before reading LPIB/timer values, acknowledging format-change status, or handling audio enable/disable interrupts must be implemented by consumers outside this chunk.

## State And Data Semantics

The macros describe bit-level state in 32-bit hardware registers. Common patterns visible in this chunk:

- Single-bit enable/status fields use masks such as `0x00000001L`, `0x00000010L`, or high-bit masks such as `0x80000000L`.
- Multi-bit fields are packed on nibble/byte boundaries for channel IDs, sample rates, channel allocation, speaker allocation, configuration defaults, sink description bytes, and IEC 60958 channel-status override data.
- Full-register fields use `0xFFFFFFFFL`, for example LPIB, timer snapshots, vendor/device IDs, stream formats, GTC counter deltas, and latency counters.
- Stream blocks 0 through 15 are structurally identical, so the stream number in the macro prefix is the only visible differentiator.
- Endpoint blocks 0 through 2 are structurally identical in this range, suggesting table-driven or generated consumers may map endpoint index to register prefix. Endpoint 3 follows the same structure until the chunk boundary, but its remaining fields are not visible here.
- Audio descriptor registers 0 through 13 have repeated fields for `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, and descriptor byte data. Descriptor 0 additionally exposes `SUPPORTED_FREQUENCIES_STEREO`.
- Multichannel pin control is split into packed even-channel pairs (`MULTICHANNEL01`, `23`, `45`, `67`) and an `ENABLE2` variant for odd channel IDs on complete endpoint blocks.

No mutable C state is declared. The real mutable state is in the hardware registers whose field layouts are represented by these constants.

## Dependencies And Integration

This header is part of `drivers/gpu/drm/amd/include/asic_reg/dcn/` and is included by several DCN 1.0 display implementation files, including DC IRQ, GPIO, translation, and resource code. This chunk has no local textual include dependencies, but it depends conceptually on companion generated address/register definition headers that provide the base register offsets corresponding to these mask/shift names.

The macro naming follows the broader AMDGPU ASIC register convention:

- Register offset headers define register addresses.
- `_sh_mask.h` headers define field shifts and masks.
- Register helper code combines address, mask, and shift constants to read, write, update, and decode fields.

The visible macro names also mirror similar generated blocks in other ASIC generation headers, so downstream code may rely on name stability across DCN/DCE variants.

## Risks

- Header-only generated data is brittle: a single incorrect mask or shift compiles cleanly but can program the wrong hardware bits at runtime.
- Repeated endpoint and stream blocks create copy/paste or generator drift risk. Endpoint 0 through 2 appear complete in this chunk, while endpoint 3 is cut off at the chunk boundary; validation must compare endpoint 3 against its continuation.
- Many fields are not self-validating. For example, packed sample rates, channel IDs, speaker allocations, sink info bytes, and IEC 60958 status override fields require consumer-side range discipline.
- `MASK` constants use an `L` suffix. Their signedness/width depends on C implementation details for `long`, though Linux builds on supported architectures normally handle these as intended. Consumers should still avoid assuming signed arithmetic semantics.
- Because no access policy is encoded here, fields that likely have write-one-to-clear, lock/snapshot, interrupt-mask, or hardware-owned semantics can be misused if consumer code treats all masks as ordinary read/write bits.
- This chunk contains audio and display-link-adjacent state, so regressions can surface as HDMI/DP audio format issues, missing hotplug audio state, incorrect channel layout, broken HBR/non-audio signaling, or latency accounting errors rather than compile failures.

## Unresolved Cross-Chunk References

- The chunk begins immediately after earlier `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL*` and HBR definitions. The full input-pin multichannel sequence and any preceding address-block context are in the previous chunk.
- The `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` block is only partially visible through its masks at line 49861. Endpoint 3 fields after this point, including likely lip-sync, HBR, sink info, hot-plug, configuration, LPIB, format-change, and audio interrupt status registers, must be resolved in the next chunk.
- Base register offsets for every macro in this chunk are not present here. They should be in companion generated register headers for DCN 1.0 and are required to understand actual MMIO addresses.
- Runtime consumers are outside this chunk. Inclusion sites show this header is used by DCN 1.0 IRQ/GPIO/resource code, but the specific audio endpoint users and register access order are not visible in this line range.
- Other chunks of this same file define unrelated DCN mask/shift surfaces and may share naming patterns or helper assumptions used when synthesizing the final per-file report.
