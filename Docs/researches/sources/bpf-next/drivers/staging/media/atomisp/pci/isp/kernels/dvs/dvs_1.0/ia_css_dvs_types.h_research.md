# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dvs/dvs_1.0/ia_css_dvs_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dvs/dvs_1.0/ia_css_dvs_types.h`
Purpose: public configuration wrapper for DVS setup. Important symbols: `struct ia_css_dvs_configuration { const struct ia_css_frame_info *info; }`. Dependencies: `ia_css_frame_public.h`. Integration/risk: tiny wrapper used only to feed width/height into block-count calculation. Study: DVS1 here is about frame geometry, not coefficient/statistics management; those live under `sdis`.
