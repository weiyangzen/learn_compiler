# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_1.0/ia_css_cnr_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_1.0/ia_css_cnr_param.h`
Purpose: parameter header for CNR1 that aliases YNR1’s param layout instead of defining new fields. Important symbols: include of `../../ynr/ynr_1.0/ia_css_ynr_param.h`. Dependencies: `type_support.h` and YNR param header. Integration/risk: strong coupling to relative include path and shared struct semantics; YNR param changes would silently affect CNR1. Study: this reuse indicates chroma NR was implemented on top of luma-NR parameter format.
