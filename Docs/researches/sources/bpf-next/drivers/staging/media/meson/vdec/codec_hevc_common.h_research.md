# Research: sources/bpf-next/drivers/staging/media/meson/vdec/codec_hevc_common.h

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_hevc_common.h`
- Purpose: shared declarations/policy helpers for HEVC-family codecs.
- Important symbols/config: parser skip constants, `VDEC_HEVC_PARSER_CMD_LEN`, `MAX_REF_PIC_NUM`, `struct codec_hevc_common`, and inline policy helpers deciding when FBC/downsample/MMU are used.
- Dependencies/integration: consumed by VP9 and likely HEVC-specific code outside this subset.
- Risks/study notes: `codec_hevc_use_fbc()` and `codec_hevc_use_downsample()` currently reduce to `is_10bit`, so 8-bit compressed paths are explicitly not handled.
