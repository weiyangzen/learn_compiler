# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_2/ia_css_sdis2.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_2/ia_css_sdis2.host.c`
Purpose: encodes SDIS2 coefficient tables for four complex components, clears coefficient pointers, allocates/loads stats buffers, and translates aligned ISP projection tables back to host arrays. Important symbols: `default_sdis2_config`, `ia_css_sdis2_horicoef_vmem_encode`, `ia_css_get_isp_dvs2_coefficients`, `ia_css_get_dvs2_statistics`, `ia_css_translate_dvs2_statistics`, allocation/free helpers. Dependencies: `hmm`, stream/binary metadata, shared DVS statistics map helper from SDIS1 side. Integration/risk: translation depends on per-row DDR alignment and copies four separate planes; projection encode functions are stubs. Study: SDIS2 statistics are stored as odd/even real/imag planes rather than the six-type DVS1 basis.
