# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_mipi.c

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_mipi.c`
Manages buffered-sensor MIPI frame buffers: it computes buffer sizes (`ia_css_mipi_frame_calculate_size()`, `calculate_mipi_buff_size()`), tracks per-port allocation refcounts, allocates/free frames and metadata, and hands buffers to the SP via host2sp updates plus `IA_CSS_PSYS_SW_EVENT_MIPI_BUFFERS_READY`. Dependencies span stream/pipe/frame/metadata APIs, `sh_css_sp`, and the global `my_css`; risks are the duplicated size-calculation logic, the ISP2401 width-padding workaround, and complex partial-allocation/error paths around metadata/frame ownership.
