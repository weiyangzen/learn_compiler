# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dpc2/ia_css_dpc2_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dpc2/ia_css_dpc2_types.h`
Purpose: public DPC2 config and fixed-point constants. Important symbols: `METRIC1_ONE_FP`, `METRIC2_ONE_FP`, `METRIC3_ONE_FP`, `WBGAIN_ONE_FP`, `struct ia_css_dpc2_config`. Dependencies: `type_support.h`. Integration/risk: bounds are encoded in host asserts, so this header is the source of truth for expected numeric domains. Study: unlike older DPC, DPC2 operates with explicit floating-point-like fixed-point metrics rather than only threshold/gain.
