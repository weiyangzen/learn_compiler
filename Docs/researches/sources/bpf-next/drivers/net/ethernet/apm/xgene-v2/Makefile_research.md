# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/Makefile

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/Makefile`
- Purpose: object list for the v2 driver.
- Important symbols/config: final module `xgene-enet-v2.o` is built from `main.o`, `mac.o`, `enet.o`, `ring.o`, `mdio.o`, and `ethtool.o`.
- Dependencies/integration: shows the v2 driver is self-contained and much smaller than the older xgene stack.
- Risks/study notes: useful map of subsystem split: port reset/MAC/rings/MDIO/ethtool.
