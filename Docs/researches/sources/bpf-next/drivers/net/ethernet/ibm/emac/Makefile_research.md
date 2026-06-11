# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/Makefile

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/Makefile`
Build rules for the IBM EMAC driver family.

- Purpose: composes `ibm_emac.o` from common core pieces plus optional media-interface helpers.
- Important symbols: always includes `mal.o core.o phy.o`; conditionally adds `zmii.o`, `rgmii.o`, `tah.o` based on platform feature configs.
- Integration role: reveals internal driver layering: MAL DMA engine, core MAC logic, PHY handling, and optional bus/interface blocks.
- Risks: build composition depends entirely on Kconfig-selected platform traits.
- Study notes: this is a classic composite embedded-MAC build, contrasting with eHEA’s hypervisor-backed architecture.
