# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc_table.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc_table.host.h`
Purpose: exposes the default CTC table object and its initializer. Important symbols: `default_ctc_table`, `ia_css_config_ctc_table`. Dependencies: `ia_css_ctc_types.h`. Integration/risk: external global is mutable, so initialization order matters. Study: same pattern is used by gamma table code later.
