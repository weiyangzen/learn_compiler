# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fpn/fpn_1.0/ia_css_fpn.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fpn/fpn_1.0/ia_css_fpn.host.h`
Purpose: declarations for FPN param encode and table DMA config helpers. Important symbols: `ia_css_fpn_encode`, `ia_css_fpn_config`, `ia_css_fpn_configure`. Dependencies: `ia_css_binary.h`, `ia_css_fpn_types.h`, `ia_css_fpn_param.h`. Integration/risk: exposes both low-level config fill and binary-level wrapper. Study: FPN uses a separate input frame that carries calibration data, not per-pixel tuning scalars.
