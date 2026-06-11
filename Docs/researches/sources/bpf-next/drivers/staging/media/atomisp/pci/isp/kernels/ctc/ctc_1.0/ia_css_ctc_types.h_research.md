# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc_types.h`
Purpose: core type/constant definitions for CTC and shared VAMEM enums. Important symbols: `IA_CSS_CTC_COEF_SHIFT`, table size macros, `enum ia_css_vamem_type`, `struct ia_css_ctc_config`, `struct ia_css_ctc_table`. Dependencies: `linux/bitops.h`. Integration/risk: this file is foundational beyond CTC; GC and GC2 include it only to reuse `ia_css_vamem_type`, so changes ripple widely. Study: comments explain the fixed-point interpretation of gains and why shift 13 exists.
