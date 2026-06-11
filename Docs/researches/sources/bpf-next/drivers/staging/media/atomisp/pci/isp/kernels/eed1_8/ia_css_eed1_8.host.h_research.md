# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/eed1_8/ia_css_eed1_8.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/eed1_8/ia_css_eed1_8.host.h`
Purpose: declaration header for EED1.8 VMEM/DMEM encoding, state init, and debug. Important symbols: `ia_css_eed1_8_vmem_encode`, `ia_css_eed1_8_encode`, `ia_css_init_eed1_8_state`. Dependencies: `ia_css_eed1_8_types.h`, `ia_css_eed1_8_param.h`. Integration/risk: EED requires both VMEM and DMEM programming phases. Study: callers should treat this as a two-part encode similar to CTC2/TDF.
