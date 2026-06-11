# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc1_5/ia_css_macc1_5_table.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc1_5/ia_css_macc1_5_table.host.c`
Purpose: defines the default MACC1.5 table as 16 identity 2x2 matrices in s1.12 form. Important symbols: `default_macc1_5_table`. Dependencies: `system_global.h`, `ia_css_macc1_5_table.host.h`. Integration/risk: static const literal avoids runtime init and is easy to reason about. Study: default table matches the documented ineffective behavior for `exp = 1`.
