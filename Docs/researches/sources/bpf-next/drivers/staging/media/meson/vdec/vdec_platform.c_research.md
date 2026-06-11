# Research: sources/bpf-next/drivers/staging/media/meson/vdec/vdec_platform.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_platform.c`
Defines SoC-specific `amvdec_format` tables and `vdec_platform` instances mapping V4L2 compressed formats to decode engine ops, codec ops, limits, capture pixel formats, and firmware blobs. Integration-wise this is the capability matrix for GXBB/GXL/GXLX/GXM/G12A/SM1, and `MODULE_FIRMWARE()` keeps the firmware ABI visible to module tooling. Risks are table drift across revisions, duplicated entries that are easy to mis-edit, and the fact that VP9 always routes through `vdec_hevc_ops` while H264/MPEG use `vdec_1_ops`.
