# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_ioctl.c

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_ioctl.c`
- Purpose: V4L2 ioctl implementation for capabilities, format enumeration, stream start/stop, control handling, buffer q/dq wrappers, and assorted legacy private ioctls.
- Important symbols/configuration: `atomisp_output_fmts[]` maps V4L2 pixel formats to CSS frame formats/mbus codes; `atomisp_start_streaming()` is the top-level stream-on sequence; `atomisp_stop_stream()` handles teardown/reset/recreation; `atomisp_qbuf_wrapper()` overloads `reserved2` for per-frame config ids; `atomisp_vidioc_default()` contains a large private-ioctl switch, but is currently short-circuited by `if (cmd) return -EINVAL;`.
- Dependencies: V4L2 ioctl/vb2 APIs, PCI config access, CSS helpers, sensor subdev operations, and many atomisp command/config helpers defined elsewhere.
- Integration role: this is the public userspace API layer over the rest of the driver. It translates V4L2 operations into sensor selection, CSS stream lifecycle, buffer/stat allocation, and parameter updates.
- Risks: private ioctl dispatch appears effectively disabled by the unconditional early return; several wrappers rely on legacy ABI misuse of `reserved/reserved2`; stream start/stop includes hardware workarounds, cache invalidation, PCI register programming, and stream recreation, so failure handling is intricate.
- Study notes: read `atomisp_start_streaming()` carefully; it is the best single summary of how media graph state, CSS state, sensor streaming, IRQs, and DFS are coordinated.
