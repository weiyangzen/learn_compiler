# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/coda-h264.c

Source group: `group-002183-f4a711fc2304`
Grouped report: `Docs/researches/groups/group-002183-f4a711fc2304_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-h264.c`
Purpose: H.264 helper logic for parsing SPS profile/level, generating filler NAL padding, mapping profile/level IDs to V4L2 enums, and patching SPS cropping in encoder output.

Important symbols/configuration:
- `coda_sps_parse_profile()`: extracts `profile_idc`/`level_idc` from an SPS NAL in an input buffer.
- `coda_h264_filler_nal()`, `coda_h264_padding()`: creates alignment filler NALs.
- `coda_h264_profile()`, `coda_h264_level()`: codec-ID to V4L2 control mapping.
- `struct rbsp` plus `rbsp_read_*`/`rbsp_write_*`: minimal RBSP bitstream parser/writer.
- `coda_h264_sps_fixup()`: rewrites SPS cropping fields for non-CODA960 encoders.

Dependencies:
- `coda.h`, vb2 buffer access, Linux bit helpers like `fls`, dimension rounding macros.
- Used from both common/control code and BIT encode/decode paths.

Integration role:
- Decoder side: helps infer reorder capability and expose parsed profile/level controls early.
- Encoder side: compensates for firmware inability to emit correct frame-crop metadata on some products, and provides header-alignment padding.

Risks:
- SPS fixup supports only a restricted subset of profiles and explicitly rejects VUI handling; streams needing those paths fail.
- Bit-level RBSP rewriting is fragile: size bounds, stop-bit placement, and field ordering must remain exact.
- `coda_find_nal_header()` assumes start-code-delimited byte stream, not length-prefixed Annex B alternatives.

Study notes:
- The SPS fixup path matters only for H.264 encode on non-960 products with non-16-aligned visible dimensions.
- The helper is intentionally narrow; it is not a general H.264 parser.
