# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/cq_enet_desc.h

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/cq_enet_desc.h`
- Purpose: Ethernet-specific completion descriptor layouts layered on top of the generic CQ descriptor format.
- Important symbols: `struct cq_enet_wq_desc`, receive completion layouts for 16/32/64-byte entries, capability macros `VNIC_RQ_CQ_ENTRY_SIZE_*`, and flag masks for SOP/EOP, RSS type, bytes written, VLAN strip state, checksum/FCoE interpretation, and packet metadata.
- Dependencies: includes `cq_desc.h`; used by ENIC RX completion logic and by code deciding extended CQ entry format (`enic_ext_cq()` is declared elsewhere).
- Integration role: supplies the bitfield contract for RX metadata delivery such as RSS hash, checksum validation, VLAN TCI, timestamps, and truncation.
- Risks/study notes: several fields are overloaded depending on mode/FCoE support; correct parsing depends on negotiated CQ entry size and patch level.
