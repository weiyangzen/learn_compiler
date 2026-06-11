# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc1_5/ia_css_ctc1_5.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc1_5/ia_css_ctc1_5.host.h`
Purpose: declares CTC1.5 encode/dump interface. Important symbols: `ia_css_ctc_encode`, `ia_css_ctc_dump`. Dependencies: `sh_css_params.h`, `ia_css_ctc1_5_param.h`. Integration/risk: `ia_css_ctc_config` is referenced but comes indirectly via included CTC1.0 header chain. Study: CTC1.5 extends the base CTC model with explicit gradient fields.
