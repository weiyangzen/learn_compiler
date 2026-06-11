## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated AMD DCN 3.1.4 register bitfield header. It defines C preprocessor constants for register field shifts and masks, almost entirely for Azalia/HD-audio codec endpoint register blocks used by AMDGPU display/audio integration. The file contains no functions, types, includes, or runtime logic in this view; its role is to provide symbolic bit positions for register programming elsewhere.

Important symbols are grouped by commented register names and follow the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible chunk covers the tail of `AZF0ENDPOINT7` pin-control audio definitions, then `AZF0INPUTENDPOINT0` through most of `AZF0INPUTENDPOINT7`. Repeated fields include audio widget capabilities, converter format, channel/stream ID, digital converter controls, stream formats, supported size/rates, input pin capabilities, unsolicited response controls, pin sense, widget control, multichannel enables, HBR response, channel allocation, hot-plug control, forced unsolicited responses, configuration default, LPIB snapshot/LPIB timer state, input status control, and infoframe fields.

Configuration details are pure register ABI constants. Examples include audio format fields such as `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, and `STREAM_TYPE`; digital audio status/control fields such as `DIGEN`, `COPY`, `NON_AUDIO`, `CC`, and `KEEPALIVE`; display-audio link fields such as `HDMI`, `DP`, `HBR_CAPABLE`, `HBR_ENABLE`, `CHANNEL_ALLOCATION`, and `INFOFRAME_VALID`; and interrupt/status fields such as `AUDIO_ENABLED_FLAG`, `AUDIO_DISABLED_FLAG`, and `AUDIO_FORMAT_CHANGED_FLAG`.

Dependencies are implicit rather than explicit: downstream driver code must combine these masks and shifts with MMIO/indirect-register access helpers from AMDGPU/DCN code. The constants use `L`-suffixed hexadecimal masks, generally fitting 32-bit register fields. Integration correctness depends on matching these constants to the actual DCN 3.1.4 hardware register layout and to companion address-definition headers, which are not visible in this chunk.

Main risks are ABI drift and copy/generated repetition. The input endpoint blocks are highly repetitive, so a single bad generated mask or shift could silently misprogram one endpoint while appearing consistent by name. Several masks cover full 32-bit fields, and high-bit masks such as `0x80000000L` may interact with signed `long` assumptions on unusual build targets, though Linux builds typically handle these through unsigned register operations in consuming code. The chunk begins mid-token (`_TAG__SHIFT`) and ends mid-define for endpoint 7, so this view is incomplete and cannot verify include guards, generation metadata, neighboring address definitions, or full endpoint coverage.

Study notes: treat this header as hardware-contract data, not hand-authored logic. When reading consumers, look for macros that take `*_MASK` and `*_SHIFT` pairs to pack or extract fields. Compare endpoint blocks structurally when debugging audio input behavior: endpoints 0-6 are visibly near-identical, while endpoint 7 is only partially visible at the end of the chunk. For compiler or tooling study, this is a stress case for preprocessing scale, macro namespace size, generated-code parsing, and preserving exact integer literal values.
