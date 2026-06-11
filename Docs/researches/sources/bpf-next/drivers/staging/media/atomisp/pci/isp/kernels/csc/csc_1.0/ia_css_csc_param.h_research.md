# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/csc/csc_1.0/ia_css_csc_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/csc/csc_1.0/ia_css_csc_param.h`
Purpose: ISP storage layout for CSC matrices. Important symbols: `struct sh_css_isp_csc_params` with `m_shift` and 3x3 signed coefficients. Dependencies: `type_support.h`. Integration/risk: `m_shift` is `u16` while coefficients are `s16`; exact width matters because encode casts directly. Study: field names are flattened (`m00`…`m22`) rather than array-based.
