## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This is a generated-style AMDGPU DCN 3.5.1 register field header. It defines bit shifts and masks for hardware registers, primarily Azalia/HDA audio controller, stream, endpoint, codec converter, pin-control, sink-info, interrupt-status, and timing/audio-format fields. There are no functions, structs, or includes in the visible chunk.

Important symbols are macro pairs using the convention:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Visible groups include `AZCONTROLLER0_*` command/RIRB/CORB/DMA-position fields, `AZALIA_*CRC*` fields, `AZF0STREAM0` through `AZF0STREAM15` FIFO and latency counter fields, and repeated `AZF0ENDPOINT0` through partial `AZF0ENDPOINT3` codec/pin-control fields. Endpoint blocks expose HDMI/DP audio capabilities, speaker/channel allocation, IEC 60958 channel-status override fields, lipsync/HBR, LPIB snapshots, format-change state, remote keepalive, and audio enable/disable interrupt status.

Dependencies are implicit rather than textual: this header is meant to be included by AMD DCN register-access code that already knows the matching register addresses, likely from a sibling offset/header file. It supplies the ABI-relevant bit layout used by read/modify/write helpers and register programming tables.

Integration role: this file is part of the ASIC register description layer. Higher-level display/audio code should not hard-code bit positions; it should use these masks/shifts when programming DCN 3.5.1 audio registers so that endpoint and stream programming remains tied to the hardware generation.

Risks and cautions:

- The file is almost certainly generated; manual edits risk desynchronizing masks from hardware specs or sibling address headers.
- Several masks use high bits such as `0x80000000L` and `0xF0000000L`; callers should use unsigned-width-aware register helpers to avoid signedness surprises.
- Repeated endpoint blocks are highly similar, so copy/paste or generation errors are hard to spot by review alone.
- This chunk ends mid-definition at `AZF0ENDPOINT3_AZALIA_F0_PIN_CO...`, so the visible view is incomplete and should not be treated as the full header.

Study notes: read this as a register field map, not behavioral code. The useful mental model is “register word plus named bitfields”: apply `MASK` to isolate/update a field and `SHIFT` to position field values. Cross-check any usage against the corresponding register-address header and the specific DCN 3.5.1 audio path being configured.
