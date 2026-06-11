# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_2/ia_css_sdis2.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_2/ia_css_sdis2.host.h`
Purpose: declarations for SDIS2 encode/statistics helpers. Important symbols: `default_sdis2_config`, coefficient encode functions, `ia_css_get_dvs2_statistics`, `ia_css_sdis2_clear_coefficients`. Dependencies: `ia_css_sdis2_types.h`, `ia_css_binary.h`, `ia_css_stream.h`, `sh_css_params.h`. Integration/risk: opaque table structs again hide binary-dependent layout. Study: host-side usage parallels SDIS1, but types are different enough that accidental mixing would be a bug.
