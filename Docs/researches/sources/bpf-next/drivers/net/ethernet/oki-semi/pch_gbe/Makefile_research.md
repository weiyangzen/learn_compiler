# Research: sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/Makefile

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/Makefile`
- Purpose: object list for the `pch_gbe` driver.
- Important symbols/configuration: `pch_gbe.o` is built from `pch_gbe_phy.o`, `pch_gbe_ethtool.o`, `pch_gbe_param.o`, and `pch_gbe_main.o`.
- Integration role: shows file-level decomposition: PHY helpers, ethtool support, module parameter parsing, and core PCI/netdev logic.
- Risks: none; this is straight build composition.
- Study notes: there is no separate MAC file even though `pch_gbe.h` has “pch_gbe_mac.c” comments; MAC helpers are implemented inside `pch_gbe_main.c` in this subset.
