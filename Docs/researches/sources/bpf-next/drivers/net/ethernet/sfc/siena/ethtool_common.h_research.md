# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/ethtool_common.h

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/ethtool_common.h`
- Purpose: declares the shared ethtool support surface used by `ethtool.c` and possibly other Siena files.
- Important symbols: prototypes for driver info, self-test, pause params, stats/string-set access, link/FEC APIs, RXNFC/RSS APIs, reset, and module EEPROM/info.
- Dependencies: mirrors the division of labor implemented in `ethtool_common.c`.
- Integration role: stable interface layer between the ethtool ops table and the larger support implementation.
- Risks/study notes: useful as an index of supported ethtool features; when auditing feature coverage, compare this header against the ops table in `ethtool.c`.
