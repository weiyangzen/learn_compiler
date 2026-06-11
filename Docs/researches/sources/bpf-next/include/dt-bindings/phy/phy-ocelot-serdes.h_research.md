# Research: sources/bpf-next/include/dt-bindings/phy/phy-ocelot-serdes.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/phy/phy-ocelot-serdes.h`
Purpose: lane-index encoding helpers for Ocelot SERDES blocks. Important symbols: `SERDES1G(x)`, `SERDES6G(x)`, `*_MAX`, and `SERDES_MAX`. Dependencies/integration: used by DT/driver code to address 1G and 6G SERDES instances in one namespace. Risks/study notes: like LAN966x, these are computed ranges, so off-by-one mistakes are the main hazard.
