# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc_1.0/ia_css_macc_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc_1.0/ia_css_macc_types.h`
Purpose: public MACC table type and topology constants. Important symbols: `IA_CSS_MACC_NUM_AXES`, `IA_CSS_MACC_NUM_COEFS`, `struct ia_css_macc_table`. Dependencies: none. Integration/risk: unlike MACC1.5 types, this header does not define a config struct; that generic config comes from GC types. Study: comments precisely document the arithmetic for both MACC1 and MACC2 using the same table struct.
