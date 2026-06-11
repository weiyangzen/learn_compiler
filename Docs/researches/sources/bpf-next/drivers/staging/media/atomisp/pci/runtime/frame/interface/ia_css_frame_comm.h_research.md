# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/frame/interface/ia_css_frame_comm.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/frame/interface/ia_css_frame_comm.h`
- Defines SP-facing “reduced” frame structs that mirror selected fields from host `ia_css_types.h` objects.
- Key structs: `ia_css_frame_sp_info`, `ia_css_buffer_sp`, `ia_css_frame_sp`, and per-plane/SP-resolution helpers. Exported converters: `ia_css_frame_info_to_frame_sp_info` and `ia_css_resolution_to_sp_resolution`.
- Integration note: this is ABI-like glue between host-side frame metadata and SP firmware layouts; field trimming and fixed-width types matter for compatibility.
