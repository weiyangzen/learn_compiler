## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.2 register bitfield header. It defines `#define` constants for register field shifts and masks, with no executable code, types, functions, or data structures visible. The visible range starts mid Azalia/HDA audio input endpoint definitions and continues into display compression/debug and audio stream descriptor fields.

Important symbol groups:

- `AZF0INPUTENDPOINT{2..7}_...`: repeated HDA/Azalia input endpoint bitfields for converter capabilities, converter format, stream/channel IDs, digital converter control, pin capabilities, unsolicited responses, pin sense, widget input enable, multichannel enable, HBR, channel allocation, hot-plug audio enable, LPIB snapshots, input status, and infoframe fields.
- `DSCC_DEBUG_*`, `DSCC_DISPCLK_DEBUG_*`, `DSCCIF_DEBUG_*`, `DSC_TOP_DEBUG_*`: debug register fields for DSC/DSCC state, including rate/output buffer fullness and initial transmit-delay state.
- `DPIA_PORT{0..5}_...`, `DPIA_PORT_ML{0..5}_...`, `DPIA_PORT_AUX{0..5}_...`, `DPIA_MU_DEBUG_ID`: debug bus/data masks for DPIA ports, main-link blocks, AUX blocks, and MU debug selection.
- `AUDIO_DESCRIPTOR{0..13}`: repeated descriptor fields for max channels, supported frequencies, descriptor byte 2, and stereo frequency capabilities.
- `AZENDPOINT0_*`, `AZINPUTENDPOINT0_*`, `AZROOT0_*`: immediate command interface data/index masks.
- `AZSTREAM0_0_OUTPUT_STREAM_DESCRIPTOR_*`: HDA output stream descriptor control/status, buffer position, cyclic buffer length, last valid index, FIFO size, format, and BDL address fields.
- `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_A...`: chunk ends while beginning the stream 1 control/status definitions.

Dependencies are implicit preprocessor dependencies: users must include this header and combine these `__SHIFT`/`_MASK` constants with register read/write helpers elsewhere. The naming convention ties fields to hardware register names, so consumers depend on exact spelling and numeric values.

Integration role: this file is ABI/binary-tooling relevant because it maps symbolic driver code to fixed MMIO register layouts for DCN 4.2 hardware. The masks define which bits are writable/readable for audio endpoint setup, debug capture, DSC/DPIA inspection, and HDA stream descriptor programming.

Risks:

- Values such as `0x80000000L` and `0xFFFFFFFFL` rely on C integer width/sign behavior; consumers should avoid accidental signed arithmetic when composing register values.
- Repeated endpoint blocks are highly copy/paste/generated; a single wrong endpoint prefix or mask would silently target the wrong field.
- Many debug fields are full-register masks, so callers must know whether reads, writes, or selector programming are safe.
- This is a partial chunk: it begins after earlier endpoint definitions and ends mid-`AZSTREAM1`, so do not assume full stream coverage from this view alone.

Study notes: treat each register field as `(value << SHIFT) & MASK`. The Azalia endpoint groups are structurally identical across endpoints 2-7, making them good candidates for pattern-based lookup but poor candidates for hand edits. The later DSCC/DPIA blocks are mostly debug observability fields, while `AZSTREAM0_0` contains operational HDA stream programming fields such as `STREAM_RUN`, `STREAM_RESET`, FIFO/error status, format, and BDL base addresses.
