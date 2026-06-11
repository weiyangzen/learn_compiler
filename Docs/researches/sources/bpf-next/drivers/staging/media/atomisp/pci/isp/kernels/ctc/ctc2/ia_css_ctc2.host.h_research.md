# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc2/ia_css_ctc2.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc2/ia_css_ctc2.host.h`
Purpose: declaration header for CTC2 encode helpers. Important symbols: `default_ctc2_config`, `ia_css_ctc2_vmem_encode`, `ia_css_ctc2_encode`. Dependencies: `ia_css_ctc2_param.h`, `ia_css_ctc2_types.h`. Integration/risk: clearly splits luma VMEM data from UV DMEM data. Study: callers must invoke both encoders to fully program the kernel.
