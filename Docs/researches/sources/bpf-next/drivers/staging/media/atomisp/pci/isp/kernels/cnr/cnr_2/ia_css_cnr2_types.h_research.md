# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_2/ia_css_cnr2_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_2/ia_css_cnr2_types.h`
Purpose: public API config for CNR2 with documented fixed-point ranges. Important symbols: `struct ia_css_cnr_config`. Dependencies: none beyond builtin types already available in this environment. Integration/risk: comments define “ineffective” values like `8191`, but the encoder does not enforce them. Study: note the clear distinction between coring controls and edge-sensitivity controls.
