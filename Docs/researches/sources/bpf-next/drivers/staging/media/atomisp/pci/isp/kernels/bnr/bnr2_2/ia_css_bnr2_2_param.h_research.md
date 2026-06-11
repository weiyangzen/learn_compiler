# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2_param.h`
Purpose: defines DMEM/ISP parameter layout for BNR2.2. Important symbols: `struct sh_css_isp_bnr2_2_params` with directional/non-directional gains, slopes, thresholds, and detail controls. Dependencies: `type_support.h` for `s32`. Integration/risk: field order mirrors the public config and is likely written directly into ISP parameter memory, so reordering or type changes are ABI-sensitive. Study: note the dark/bright split and separate directional vs non-directional controls.
