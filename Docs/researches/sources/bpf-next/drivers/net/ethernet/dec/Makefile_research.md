# Research: sources/bpf-next/drivers/net/ethernet/dec/Makefile

Source group: `group-002443-e141cd0e861e`
Grouped report: `Docs/researches/groups/group-002443-e141cd0e861e_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/Makefile`
- Purpose: vendor-level build glue for DEC Ethernet drivers.
- Important symbols/configuration: only `obj-$(CONFIG_NET_TULIP) += tulip/`.
- Dependencies/integration: ties the vendor menu to the Tulip subdirectory build.
- Risks: none beyond configuration reachability.
- Study notes: confirms the DEC subtree in this prompt is effectively the Tulip family plus related descendants.
