# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_subdev.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_subdev.h`
**Purpose:** core AtomISP V4L2 subdevice/state header, defining the ISP-facing media entity, video pipe, per-pad formats, and cached CSS parameter/state objects. **Key symbols:** `atomisp_video_pipe`, `atomisp_css_params`, `atomisp_subdev_params`, `atomisp_sub_device`, pad constants, EXP ID limits, and format-conversion lookup APIs. **Deps/integration:** tightly coupled to V4L2/media graph types, videobuf2, AtomISP internal headers, and many `ia_css_*` configuration structs; this is the glue contract used by registration, streaming, metadata/stat queues, and per-frame parameter plumbing. **Risks/study notes:** heavy shared mutable state with explicit lock ordering (`vb_queue_mutex` before `isp->mutex`) and multiple buffer lists makes concurrency the main hazard; the duplicated declaration of `atomisp_find_in_fmt_conv_by_atomisp_in_fmt()` for ISP2400/2401 suggests legacy split support packed into one ABI surface.
