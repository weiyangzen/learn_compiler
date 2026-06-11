# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-video.c

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-video.c`
- Purpose: V4L2 ioctl/vb2 implementation for VISL. It owns format negotiation, queue setup/start/stop, request validation, buffer preparation, and codec/decoded-format tables.
- Important symbols/config: `visl_coded_fmts[]` is the core config table linking coded fourcc, frame-size limits, required controls, and allowed decoded formats; `visl_ioctl_ops`, `visl_qops`, `visl_queue_init`, `visl_request_validate`; `visl_set_current_codec`, `visl_tpg_init`, `visl_set_default_format`.
- Dependencies/integration/risk: depends on TPG, vb2-vmalloc, v4l2 mem2mem, `visl_debugfs_clear_bitstream`, and control sets exported from `visl-core.c`. Visible risks: `visl_buf_prepare()` only validates/sets plane 0 despite multi-plane formats, `visl_stop_streaming()` clears debugfs blobs device-wide rather than per-context, and `ENUM_ALL` capture-format enumeration exposes extended decoded formats outside the active codec’s normal set.
