# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-v4l2.c

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-v4l2.c`
- Purpose: V4L2/media-controller front end for IPU3, covering subdev ops, buffer queue ops, ioctl handlers, control handling, and node/subdev registration.
- Important symbols: `imgu_subdev_*`, `imgu_vb2_*`, `imgu_fmt()`, `imgu_v4l2_register()`, `imgu_v4l2_unregister()`, `imgu_node_to_v4l2()`, mode control `V4L2_CID_INTEL_IPU3_MODE`.
- Dependencies: core kernel V4L2/media/vb2 APIs, `ipu3.h`, `ipu3-dmamap.h`, and CSS helpers such as `imgu_css_fmt_set`, `imgu_css_fmt_try`, `imgu_css_meta_fmt_set`, `imgu_s_stream`.
- Integration role: bridges userspace video/meta nodes to CSS queues and subdev state; it decides format propagation, selection rectangles, when the full pipeline may start, and how buffers become CSS buffers.
- Risks: selection setters store rectangles with no visible clamping here; pipeline start/stop spans multiple locks and global `imgu->streaming`; `imgu_fmt()` allocates temporary per-queue copies in try mode and mixes CSS binary selection with node state updates.
- Study notes: read this with `ipu3.c` and `ipu3.h`; the main mental model is “all enabled nodes across enabled pipes must be ready before actual CSS streaming starts”.
