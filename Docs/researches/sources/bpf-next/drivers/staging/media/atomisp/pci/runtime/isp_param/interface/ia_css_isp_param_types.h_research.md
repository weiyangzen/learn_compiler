# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isp_param/interface/ia_css_isp_param_types.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isp_param/interface/ia_css_isp_param_types.h`
- Defines the parameter-class taxonomy and the core descriptor structs used by the ISP-param subsystem.
- Important types: `enum ia_css_param_class`, `ia_css_isp_param_host_segments`, `ia_css_isp_param_css_segments`, `ia_css_isp_param_isp_segments`, `ia_css_isp_param_memory_offsets`, and `union ia_css_all_memory_offsets`. `IA_CSS_ISP_DMEM`/`VMEM` aliases and `IA_CSS_NUM_ISP_MEMORIES` preserve older driver expectations.
- ABI/study note: the union layout with class-indexed pointer slots is central to binary-info/firmware offset interpretation; class count and memory count must stay aligned with firmware contracts.
