# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/enet.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/enet.h`
- Purpose: register map and prototypes for v2 port/ECC/link-resume control.
- Important symbols/config: reset/shim/ECC registers (`ENET_CLKEN`, `ENET_SRST`, `BLOCK_MEM_RDY`), coherent bits (`DEVM_ARAUX_COH`, `DEVM_AWAUX_COH`), and link-forcing registers.
- Dependencies/integration: consumed by `enet.c` and transitively by `main.c` through `main.h`.
- Risks/study notes: constants are hardware-contract critical; there is a typo in the trailing include-guard comment, but the guard itself is correct.
