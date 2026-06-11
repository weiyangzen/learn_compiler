## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is a register bitfield definition header for AMD DCN 3.0.2 hardware. It contains no executable logic, only preprocessor constants of the form `REG__FIELD__SHIFT` and `REG__FIELD__MASK`, grouped by `// addressBlock:` comments. Its role is to let driver code encode/decode MMIO register fields without hardcoding bit positions.

Important visible symbol groups:
- Legacy VGA register blocks: `CRT*`, `GRA*`, and `ATTR*` define classic CRT controller, graphics, and attribute register fields such as cursor, sync, display pitch, graphics mode, and palette bits.
- Azalia/HDA codec control blocks: large `AZALIA_F2_*`, `AZALIA_F0_*`, and `AZF0*` families cover converter format, stream/channel IDs, digital converter flags, pin/widget control, pin sense, unsolicited response, capability registers, speaker/channel allocation, lipsync, HBR, codec channel-status overrides, and sink-identification data.
- Descriptor/status arrays: `AUDIO_DESCRIPTOR0..13`, `SINK_DESCRIPTION0..17`, `AZALIA_*CRC*`, and per-stream `AZF0STREAM*_*` blocks show repeated indexed register layouts for descriptors, sink strings, CRC capture, and latency/fifo accounting.
- Endpoint-specialized replicas: `AZF0ENDPOINT0_*` and `AZF0ENDPOINT1_*` duplicate the same audio/pin concepts per endpoint instance, indicating the driver must select the correct endpoint-local register namespace.

Dependencies and integration role:
- This header depends only on the C preprocessor, but it is meant to be consumed by lower-level register-access code elsewhere in the AMD DRM stack.
- The naming scheme strongly suggests a generated hardware interface layer: software reads/writes raw registers, then uses these constants to shift/mask specific fields.
- `addressBlock` comments are the main structural map; they partition unrelated hardware domains inside one large ASIC register namespace.

Risks and sharp edges:
- No type safety or validation: using the wrong `SHIFT/MASK` pair still compiles and can silently program the wrong bits.
- Heavy duplication across F0/F2, input/output, endpoint, and stream variants makes copy/paste mistakes likely.
- Similar names hide meaningful distinctions, e.g. output vs input converter/pin controls, or combined multichannel registers versus split `MULTICHANNEL1/3/5/7` forms.
- This is a partial chunk and it ends mid-symbol (`AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CO`), so any study of completeness or neighboring definitions must wait for adjacent chunks.

Study notes:
- Read by `addressBlock`, not linearly.
- For any register field, always pair `__SHIFT` with its matching `__MASK`; many fields are single-bit enables, but others are packed multi-bit enums.
- The repeated descriptor/stream/endpoint sections are useful templates: once one block is understood, the indexed siblings usually differ only by instance number.
- For audio-related work, the highest-signal clusters in this chunk are converter format, pin capability/control, sink info, codec status override, and per-stream latency/CRC registers.
