# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i_formats.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i_formats.c`
Defines the supported V4L2-to-hardware format table and enumeration helpers for the rotate engine. Important content: broad RGB and YUV support, per-format plane counts and subsampling, and `ROTATE_FLAG_OUTPUT` filtering in `rotate_enum_fmt` so not every input format is allowed on capture buffers. Risks/study note: comments explicitly note unsupported hardware formats left out of the table, and output YUV is normalized to a smaller set than input support.
