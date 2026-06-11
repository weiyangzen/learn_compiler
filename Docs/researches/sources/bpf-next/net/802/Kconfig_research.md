# Research: sources/bpf-next/net/802/Kconfig

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/802/Kconfig`
- Purpose: build configuration for generic IEEE 802.x protocol support pieces.
- Important symbols/config: `STP`, `GARP`, `MRP`; `GARP` selects `STP`, `STP` selects `LLC`.
- Dependencies: Kconfig-level only.
- Integration role: gates compilation of STP SAP demux plus GARP/MRP registration-protocol implementations.
- Risks: none in code, but `GARP`/`MRP` are standalone tristates and may be enabled independently of VLAN features that use them.
- Study notes: `MRP` has no implicit `STP`/`LLC` dependency here because it uses Ethernet packet type, unlike GARP.
