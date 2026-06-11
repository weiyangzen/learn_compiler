# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_v4l2.h

Source group: `group-002225-43420148b38e`
Grouped report: `Docs/researches/groups/group-002225-43420148b38e_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_v4l2.h`
- Purpose: small public header for the V4L2 layer.
- Important symbols: `HANTRO_FORCE_POSTPROC`, `HANTRO_AUTO_POSTPROC`, `hantro_ioctl_ops`, `hantro_queue_ops`, `hantro_reset_raw_fmt()`, `hantro_reset_fmts()`, `hantro_get_format_depth()`, `hantro_get_default_fmt()`.
- Dependencies: `hantro.h` for `struct hantro_ctx` and format types.
- Integration role: exposes the V4L2-facing ops table and format-reset helpers to the rest of the driver.
- Risks: postproc policy is represented as plain booleans, so call sites rely on convention rather than a stronger enum.
- Study notes: this header is the minimal surface needed by platform/codec code to reuse the common V4L2 layer.
