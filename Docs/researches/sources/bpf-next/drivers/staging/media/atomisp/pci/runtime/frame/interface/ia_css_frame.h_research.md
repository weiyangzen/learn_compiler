# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/frame/interface/ia_css_frame.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/frame/interface/ia_css_frame.h`
- Public frame/frame-info API: initialize geometry/format, validate info, allocate/free frames, compare types, initialize planes, and derive DMA port config.
- Important entry points: `ia_css_frame_info_set_width`, `ia_css_frame_info_init`, `ia_css_frame_init_planes`, `ia_css_frame_allocate_with_buffer_size`, `ia_css_dma_configure_from_info`, `ia_css_frame_pad_width`.
- Integration note: this is the host-facing contract for the implementation in `frame.c`; it also exposes DMA coupling via `struct dma_port_config`.
