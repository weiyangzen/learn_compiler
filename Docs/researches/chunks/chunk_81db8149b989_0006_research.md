# Chunk Research: chunk_81db8149b989_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 13009-13271

## Scope

This chunk is the final section of the generated-style DCN 3.0.1 register offset header. It contains C preprocessor constants only: 228 `#define` macros for Azalia/HD-audio indirect endpoint register indices, plus address-block comments and the file-level `#endif`. There are no functions, structs, enums, storage definitions, or executable statements in this range.

The range starts in the middle of the `azf0endpoint7_endpointind` output endpoint block at `ixAZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR9`, completes output endpoint 7's pin/audio-status register-index list, then defines complete repeated `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind` input endpoint blocks.

## APIs And Data Defined

- `ixAZF0ENDPOINT7_*` tail constants define indirect register indices for output endpoint 7:
  - Audio descriptor indices 9-13 at `0x0031`-`0x0035`.
  - Multichannel, lipsync, and HBR controls at `0x0036`-`0x0038`.
  - Sink info indices 0-8 at `0x003a`-`0x0042`.
  - Hot-plug, forced unsolicited-response, default configuration, multichannel mode, and channel-status override indices at `0x0054`-`0x0061`.
  - Association info, digital-output status, LPIB snapshot/value/timer, coding type, format-change, wireless display identification, remote keepalive, audio enable status, and audio enable/disable/format-change interrupt status at `0x0062`-`0x006e`.
- `ixAZF0INPUTENDPOINT0_*` through `ixAZF0INPUTENDPOINT7_*` define eight symmetrical input endpoint indirect-index blocks. Each block has:
  - Input converter widget capabilities, converter format, channel/stream ID, digital converter control, stream formats, and supported size/rates at `0x0001`-`0x0006`.
  - Input pin widget capabilities, pin capabilities, unsolicited response, input pin sense response, and widget control at `0x0020`-`0x0024`.
  - Multichannel enable, multichannel enable2, and HBR response at `0x0036`-`0x0038`.
  - Channel allocation, hot-plug control, forced unsolicited-response, and default configuration at `0x0053`-`0x0056`.
  - LPIB snapshot control, LPIB, LPIB timer snapshot, input status control, and input infoframe at `0x0064`-`0x0068`.
- The source comments declare every visible input block's address-block base as `0x0`, meaning these `ix...` values are offsets inside the per-endpoint indirect register namespace rather than direct MMIO addresses.

## Control Flow

There is no direct control flow. The macros are compile-time constants used by AMD display/audio code when it selects an endpoint index/data MMIO window and then reads or writes an indirect codec register.

Runtime control flow is external to this header. A consumer must select a direct endpoint window such as `mmAZF0ENDPOINT7_AZALIA_F0_CODEC_ENDPOINT_INDEX`/`DATA` or `mmAZF0INPUTENDPOINT<n>_AZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX`/`DATA`, write one of these `ix...` indices, and then access the data register. Sequencing for hot-plug reporting, unsolicited responses, LPIB snapshots, HBR enablement, channel allocation, infoframe updates, and interrupt status handling lives in driver code and hardware programming sequences outside this chunk.

## State And Data Effects

- This chunk allocates no runtime state and mutates nothing by itself.
- The constants are state-critical indirectly because each value selects a hardware codec register behind an indexed Azalia endpoint access path.
- The eight input endpoint blocks are structurally identical. That symmetry is an important invariant for code that chooses an endpoint by instance number and expects the same register layout for all input endpoints 0-7.
- The output endpoint 7 tail uses a broader output-pin surface than the input endpoints, including audio descriptors, sink info, channel-status overrides, digital output status, coding/format status, remote keepalive, and audio enable/disable/format interrupt status.
- The input endpoints expose capture/input-side state surfaces: converter stream format and channel/stream ID, pin sense and widget control, multichannel channel mapping, hot-plug/audio enabled state, LPIB snapshots, input activity/layout status, and input infoframe fields.

## Dependencies

- The direct MMIO index/data registers needed to use these indirect indices are defined earlier in the same header. Relevant visible companions outside this chunk include `mmAZF0ENDPOINT7_AZALIA_F0_CODEC_ENDPOINT_INDEX`/`DATA` and `mmAZF0INPUTENDPOINT0..7_AZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX`/`DATA`, all with `_BASE_IDX 2`.
- Field meanings depend on the matching DCN 3.0.1 shift/mask header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`; this offset header only names registers and their indirect indices.
- The header guard starts before this range (`_dcn_3_0_1_OFFSET_HEADER`) and closes at line 13271. Inclusion semantics depend on the full file.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` includes both `dcn_3_0_1_offset.h` and `dcn_3_0_1_sh_mask.h`, so DMUB/DCN 3.0.1 display code is a visible consumer of these generated register definitions.
- Numeric values are generated from AMD ASIC register descriptions. Manual edits require synchronization with the hardware database and matching shift/mask definitions.

## Risks And Invariants

- Boundary risk: the chunk starts mid-output-endpoint block. The address-block comment and earlier endpoint 7 converter, pin capability, pin sense, widget control, channel speaker, and audio descriptor 0-8 indices are before line 13009.
- Output and input endpoint macro names are very similar. Accidentally using `AZF0ENDPOINT7` output indices with an `AZF0INPUTENDPOINT7` input endpoint window, or vice versa, can address the wrong indirect register while still compiling.
- Repeated input endpoint blocks must remain identical unless the hardware specification explicitly diverges. A single wrong value in one endpoint can create endpoint-specific audio capture/status failures that are hard to detect by inspection.
- Apparent gaps are hardware-defined. For example, output endpoint 7 skips from sink info `0x0042` to hot-plug control `0x0054`, and input endpoints skip from HBR `0x0038` to channel allocation `0x0053`; consumers should not synthesize missing indices.
- These macros do not encode access type, write-one-to-clear behavior, polling requirements, snapshot locking rules, interrupt acknowledgement semantics, or ordering constraints. Those rules must come from the matching masks/specification and consuming driver code.
- The file ends immediately after this chunk, so any missing final newline/header-guard change would affect all users of `dcn_3_0_1_offset.h`.

## Unresolved Cross-Chunk References

- The earlier part of `azf0endpoint7_endpointind`, including the address-block comment and output endpoint 7 converter/pin/audio descriptor 0-8 indices, is before line 13009.
- Direct endpoint index/data MMIO definitions for output endpoint 7 and input endpoints 0-7 are earlier in the same file, outside this chunk.
- Field-level masks and shifts for every register named here are in the companion shift/mask header, outside this chunk.
- Consumer code that maps these macros into register lists, endpoint selection logic, audio hot-plug handling, infoframe handling, LPIB snapshots, and interrupt flows is outside this chunk.
- The generated-source metadata or ASIC register database that produced these constants is not visible in this source slice.
