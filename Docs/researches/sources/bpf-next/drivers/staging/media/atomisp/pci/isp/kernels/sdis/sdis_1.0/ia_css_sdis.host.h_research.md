# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_1.0/ia_css_sdis.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_1.0/ia_css_sdis.host.h`
Purpose: declarations for SDIS1 coefficient/projection encode, statistic translation, buffer allocation, and info sizing. Important symbols: `default_sdis_config`, `ia_css_get_dvs_statistics`, `ia_css_sdis_init_info`, `ia_css_sdis_clear_coefficients`. Dependencies: `ia_css_sdis_types.h`, `ia_css_binary.h`, `ia_css_stream.h`, `sh_css_params.h`. Integration/risk: coefficient/projection table structs are intentionally opaque because size is binary-dependent. Study: use byte-size helpers before allocating coefficient tables externally.
