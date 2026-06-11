# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref_state.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref_state.h`
Purpose: DMEM state struct tracking input/output reference buffer indices. Important symbols: `struct sh_css_isp_ref_dmem_state`. Dependencies: `type_support.h`. Integration/risk: tiny state used by `ia_css_init_ref_state` and presumably consumed by ISP firmware. Study: index initialization shows double-buffer rotation semantics.
