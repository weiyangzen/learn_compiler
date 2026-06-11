# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_2/ia_css_cnr2.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_2/ia_css_cnr2.host.c`
Purpose: provides defaults, direct field-copy encoding, debug trace, and state zeroing for CNR2. Important symbols: `default_cnr_config`, `ia_css_cnr_encode`, `ia_css_cnr_debug_dtrace`, `ia_css_init_cnr2_state`. Dependencies: `ia_css_cnr2_types.h`, `ia_css_cnr2_param.h`, debug helpers. Integration/risk: encode path performs no range checks despite `u16` semantics in the public config; there is a forward declaration of `ia_css_cnr_dump` but no definition in this file, so implementation must live elsewhere or remain unresolved. Study: defaults bias vertical sense gains higher than horizontal ones.
