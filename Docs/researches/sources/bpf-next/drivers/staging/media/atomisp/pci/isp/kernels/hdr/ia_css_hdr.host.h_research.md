# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/hdr/ia_css_hdr.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/hdr/ia_css_hdr.host.h`
Purpose: declaration header for HDR config initialization. Important symbols: `default_hdr_config`, `ia_css_hdr_init_config`. Dependencies: `ia_css_hdr_param.h`, `ia_css_hdr_types.h`. Integration/risk: only init/encode is exposed, no debug or state helper. Study: the API is shallow because the underlying public types are already nested.
