# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isp_param/interface/ia_css_isp_param.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isp_param/interface/ia_css_isp_param.h`
- Public API for managing ISP parameter memory descriptors across host, CSS DDR, and ISP-visible address spaces.
- Exposes setters/getters for descriptor tables, allocation/destruction helpers, firmware-offset loading, host→DDR copying, memory-interface initialization, and pipeline-enable control.
- Integration note: this header defines the lifecycle around `ia_css_isp_param_*_segments` objects declared in `ia_css_isp_param_types.h`.
