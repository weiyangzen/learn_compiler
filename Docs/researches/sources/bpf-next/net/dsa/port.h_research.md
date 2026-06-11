# Research: sources/bpf-next/net/dsa/port.h

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/port.h`
- Purpose: declarations for per-port DSA services.
- Important symbols: prototypes for bridge/LAG/FDB/MDB/VLAN/MRP/HSR/phylink/tag_8021q/conduit functions.
- Dependencies/integration: central include for other DSA implementation files.
- Risks/study notes: breadth of prototypes mirrors how much cross-file behavior is port-centric.
