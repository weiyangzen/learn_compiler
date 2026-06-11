# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/hdr/ia_css_hdr.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/hdr/ia_css_hdr.host.c`
Purpose: copies HDR test/config parameters into ISP structs. Important symbols: `ia_css_hdr_init_config` and nested copies into `irradiance`, `deghost`, `exclusion`. Dependencies: `ia_css_hdr.host.h`. Integration/risk: no validation or default definition appears in this file despite `default_hdr_config` being declared in the header; implementation likely exists elsewhere. Study: current HDR support appears test-oriented rather than a full tuning surface.
