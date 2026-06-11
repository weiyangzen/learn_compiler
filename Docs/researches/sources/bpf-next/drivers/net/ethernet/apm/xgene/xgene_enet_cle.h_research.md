# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_cle.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_cle.h`
- Purpose: CLE register map, bit encodings, enums, and software structures for classifier programming.
- Important symbols/config: parser node/branch/dbptr structs, DRAM region enums, command types, RSS sideband/IDT layouts, and `struct xgene_enet_cle`.
- Dependencies/integration: shared contract for `xgene_enet_cle.c` and any hardware-mode setup that programs the classifier.
- Risks/study notes: this is effectively the microcode schema for CLE programming; incorrect bit positions or enum values will misprogram hardware without type-level protection.
