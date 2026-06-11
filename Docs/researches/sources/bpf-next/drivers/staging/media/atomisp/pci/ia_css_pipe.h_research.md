# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_pipe.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_pipe.h`
Internal pipe representation and per-mode binary bundles. `struct ia_css_pipe` owns config/info, pipeline graph, stream backpointer, staging frame infos, continuous-capture buffers, metadata buffers, mode-specific unions (`preview/video/capture/yuvpp`), and a unique `pipe_num` reused as pipeline/thread id. `sh_css_param_update_isp_params()` is the internal bridge from host params to live ISP state; `ia_css_pipe_map_queue()` likely connects buffer queues. Risks: large mutable struct with per-mode unions, shared child-pipe pointers, and pipe/thread identity coupling.
