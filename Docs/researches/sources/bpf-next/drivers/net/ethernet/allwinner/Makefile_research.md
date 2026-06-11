# Research: sources/bpf-next/drivers/net/ethernet/allwinner/Makefile

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/allwinner/Makefile`
- Build glue for the Allwinner Ethernet directory.
- Important symbols/configuration: `obj-$(CONFIG_SUN4I_EMAC) += sun4i-emac.o`.
- Dependencies: `CONFIG_SUN4I_EMAC`.
- Integration role: compiles the single-driver object when enabled.
- Risks/study notes: none.
