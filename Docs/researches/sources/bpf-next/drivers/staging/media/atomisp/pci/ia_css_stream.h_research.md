# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_stream.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_stream.h`
Internal stream object. `struct ia_css_stream` ties together public stream config/info, RX/CSI config, an array of pipes, continuous-capture flags, live `ia_css_isp_parameters` storage, and runtime booleans like `started`. Helper functions expose specific binaries (shading/DVS/3A), coefficient extraction, parameter init/uninit, and testing hooks. Risk area is shared ownership across stream, pipes, and per-frame parameter blocks.
