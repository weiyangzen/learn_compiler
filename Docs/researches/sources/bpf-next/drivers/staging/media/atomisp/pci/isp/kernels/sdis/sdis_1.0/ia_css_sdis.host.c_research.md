# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_1.0/ia_css_sdis.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_1.0/ia_css_sdis.host.c`
Purpose: encodes SDIS1 coefficient tables with padding, computes info sizes, allocates/loads ISP statistics buffers, and translates DVS1 projections back to host layout. Important symbols: `default_sdis_config`, `ia_css_sdis_horicoef_vmem_encode`, `ia_css_sdis_vertcoef_vmem_encode`, `ia_css_get_isp_dis_coefficients`, `ia_css_sdis_init_info`, `ia_css_get_dvs_statistics`, allocation/free helpers. Dependencies: `hmm`, `ia_css_stream`, binary DIS metadata, shared SDIS macros/types. Integration/risk: encode functions assume packed row-major coefficient arrays and exact size/alignment formulas; allocation and translation routines depend on binary-provided padded dimensions. Study: this file is the DVS1 mirror of the more specialized SDIS2 implementation.
