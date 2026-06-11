# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/de/de_1.0/ia_css_de_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/de/de_1.0/ia_css_de_types.h`
Purpose: public API config for DE1 demosaic. Important symbols: `struct ia_css_de_config` with `ia_css_u0_16` fields. Dependencies: none beyond shared fixed-point typedefs. Integration/risk: comments tie `c1/c2` thresholds to NR config semantics, showing cross-kernel tuning coupling. Study: range and ineffective defaults are documented here, not enforced in code.
