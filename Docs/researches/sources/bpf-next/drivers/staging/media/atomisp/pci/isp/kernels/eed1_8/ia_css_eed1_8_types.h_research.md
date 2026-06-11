# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/eed1_8/ia_css_eed1_8_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/eed1_8/ia_css_eed1_8_types.h`
Purpose: public API config for Edge Enhanced Demosaic 1.8. Important symbols: `IA_CSS_NUMBER_OF_DEW_ENHANCE_SEGMENTS`, `struct ia_css_eed1_8_config`. Dependencies: `type_support.h`. Integration/risk: large config surface with many paired dark/bright controls and segment arrays; correctness depends on caller honoring monotonic/size constraints enforced later by asserts. Study: this is one of the richest tuning structs in the subset and drives both scalar and vector tables.
