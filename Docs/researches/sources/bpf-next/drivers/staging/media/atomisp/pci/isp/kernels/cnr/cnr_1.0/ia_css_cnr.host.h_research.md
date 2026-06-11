# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_1.0/ia_css_cnr.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_1.0/ia_css_cnr.host.h`
Purpose: declaration header for CNR1 state initialization. Important symbols: `ia_css_init_cnr_state`. Dependencies: `ia_css_cnr_param.h`. Integration/risk: exposes only a raw `void *` plus size, reinforcing that state layout is hidden. Study: CNR1 reuses YNR params via the param header rather than defining its own struct here.
