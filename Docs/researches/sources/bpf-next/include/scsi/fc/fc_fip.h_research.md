# Research: sources/bpf-next/include/scsi/fc/fc_fip.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/fc/fc_fip.h`
- Purpose: Fibre Channel over Ethernet Initialization Protocol definitions for discovery, login services, control, VLAN discovery, and VN2VN.
- Important symbols: `struct fip_header`, descriptor base `struct fip_desc`, and descriptor variants (`fip_pri_desc`, `fip_mac_desc`, `fip_fab_desc`, `fip_vn_desc`, `fip_fka_desc`, etc.); opcode/subcode enums and flag enums define the protocol matrix.
- Dependencies/integration: relies on FC name-server feature structures and is used by FCoE control-plane code and sysfs-visible controller/FCF state.
- Risks: descriptor parsing is length-driven and packed, with critical vs non-critical type space split; comments tie semantics to specific T11 revisions, so exact field layout matters.
- Study notes: understand FIP as a descriptor protocol layered under one fixed header. The descriptor type enum is the main map for parsers.
