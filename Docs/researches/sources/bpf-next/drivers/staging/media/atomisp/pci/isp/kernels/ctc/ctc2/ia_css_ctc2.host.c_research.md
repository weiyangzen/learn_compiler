# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc2/ia_css_ctc2.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc2/ia_css_ctc2.host.c`
Purpose: encodes newer CTC2 into separate VMEM and DMEM layouts, with default config and saturating slope calculation. Important symbols: `default_ctc2_config`, `ctc2_slope`, `ia_css_ctc2_vmem_encode`, `ia_css_ctc2_encode`. Dependencies: `IA_CSS_CTC_COEF_SHIFT`, `SH_CSS_BAYER_MAXVAL`, VMEM layout macros. Integration/risk: `ia_css_ctc2_encode` takes non-const `from` even though it only reads; VMEM encode assumes 4 repeated shuffle blocks of 16 entries and hardcodes zero padding, so layout is tightly coupled to vector ISA. Study: contrast with CTC1.5, which stores explicit shift factors instead of pre-expanded shuffle tables.
