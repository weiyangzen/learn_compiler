# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc.h

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc.h`
- Purpose: TC-facing public header defining offload action enums for Sparx5 VCAP/ES0 encoding plus exported flower/matchall/setup entry points.
- Important symbols: enums for port-mask mode, forwarding select, outer/inner VLAN tag behaviors, TPID/VID/PCP/DEI selectors; prototypes `sparx5_port_setup_tc()`, `sparx5_tc_matchall()`, `sparx5_tc_flower()`.
- Dependencies: Linux flow offload, packet classifier, and netdevice headers.
- Integration role: shared vocabulary between generic TC entry code and the VCAP action-encoding logic in flower handling.
- Risks: these enums are hardware semantic encodings; misuse would silently program wrong VCAP actions rather than fail at compile time.
- Study notes: most enums map directly onto ES0/IS2 action fields used later in `sparx5_tc_flower.c`.
