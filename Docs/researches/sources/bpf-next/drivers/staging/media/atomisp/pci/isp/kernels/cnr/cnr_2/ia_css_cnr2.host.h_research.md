# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_2/ia_css_cnr2.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_2/ia_css_cnr2.host.h`
Purpose: host API for CNR2 encode/debug/state init. Important symbols: `default_cnr_config`, `ia_css_cnr_encode`, `ia_css_cnr_dump`, `ia_css_cnr_debug_dtrace`, `ia_css_init_cnr2_state`. Dependencies: `ia_css_cnr2_types.h`, `ia_css_cnr2_param.h`. Integration/risk: clean separation between public config and ISP param layout; unresolved dump implementation is the main thing to verify in the wider tree. Study: this is the primary entry point for still-image chroma NR tuning on ISP2 per comments in the types file.
