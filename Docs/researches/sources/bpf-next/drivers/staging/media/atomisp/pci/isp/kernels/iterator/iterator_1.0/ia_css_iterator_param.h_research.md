# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/iterator/iterator_1.0/ia_css_iterator_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/iterator/iterator_1.0/ia_css_iterator_param.h`
Purpose: defines public configuration wrapper and ISP struct for iterator metadata. Important symbols: `ia_css_iterator_configuration`, `sh_css_isp_iterator_isp_config`. Dependencies: `ia_css_types.h`, `ia_css_frame_public.h`, `ia_css_frame_comm.h`. Integration/risk: this is metadata transport, not algorithm tuning, so correctness depends on helper conversion functions. Study: all fields are structured frame/SP descriptors rather than scalar knobs.
