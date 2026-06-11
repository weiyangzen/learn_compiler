# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fpn/fpn_1.0/ia_css_fpn_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fpn/fpn_1.0/ia_css_fpn_types.h`
Purpose: public table/config types for FPN. Important symbols: `struct ia_css_fpn_table`, `struct ia_css_fpn_configuration`. Dependencies: none besides shared integer typedefs. Integration/risk: comment says `shift` should make max table data < 64; host code does not enforce that. Study: note the discrepancy that host encode ignores `from->enabled` and checks `data != NULL` instead.
