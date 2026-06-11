# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc1_5/ia_css_macc1_5_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc1_5/ia_css_macc1_5_types.h`
Purpose: public config/table types for MACC1.5. Important symbols: axis/coef count macros, `struct ia_css_macc1_5_table`, `struct ia_css_macc1_5_config`. Dependencies: none beyond integer types. Integration/risk: comments document the effective arithmetic and fixed-point meaning of `exp`; table values must match that exponent. Study: same 16-axis topology as MACC1.0, but explicit exponent changes output shift.
