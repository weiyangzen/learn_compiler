# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/de/de_1.0/ia_css_de_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/de/de_1.0/ia_css_de_param.h`
Purpose: DE1 ISP parameter struct. Important symbols: `struct sh_css_isp_de_params` with `pixelnoise` and two coring thresholds. Dependencies: `type_support.h`. Integration/risk: all fields are signed 32-bit storage even though public API uses unsigned fixed-point types. Study: host encode handles the fixed-point conversion.
