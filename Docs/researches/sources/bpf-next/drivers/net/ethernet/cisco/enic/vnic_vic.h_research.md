# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_vic.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_vic.h`
Purpose: provisioning-info ABI declarations for VIC TLV blobs.
Important symbols/configuration: Cisco OUI/type constants, enums for generic TLV types and OS types, packed `struct vic_provinfo` with flexible TLV array, helper macro `VIC_PROVINFO_ADD_TLV`, and size caps.
Dependencies/integration: paired with `vnic_vic.c`; payload eventually goes through provisioning devcmds.
Risks: all integer fields are documented as network byte order, so host code must convert explicitly.
Study notes: useful when tracing provisioning support in ENIC control paths not shown here.
