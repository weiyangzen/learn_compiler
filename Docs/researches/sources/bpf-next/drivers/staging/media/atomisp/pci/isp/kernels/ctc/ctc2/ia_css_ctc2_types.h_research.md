# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc2/ia_css_ctc2_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc2/ia_css_ctc2_types.h`
Purpose: public configuration for CTC2 polygonal tone control. Important symbols: `struct ia_css_ctc2_config`. Dependencies: none beyond integer types. Integration/risk: comments describe ordering constraints for knee points, but enforcement occurs only via asserts in the encoder. Study: Y and UV controls are separate, with Y using six gain points and UV using one line segment.
