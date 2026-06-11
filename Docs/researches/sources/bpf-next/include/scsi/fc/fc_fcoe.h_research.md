# Research: sources/bpf-next/include/scsi/fc/fc_fcoe.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/fc/fc_fcoe.h`
- Purpose: Fibre Channel over Ethernet encapsulation definitions, including headers, trailer, addressing, and FCoE LESB stats block.
- Important symbols: `FC_FCOE_OUI`, `FC_FCOE_FLOGI_MAC`, `struct fcoe_hdr`, `struct fcoe_crc_eof`, `struct fcoe_fc_els_lesb`, and `fc_fcoe_set_mac()`.
- Dependencies/integration: used by FCoE framing/sysfs/libfc layers; depends on FC SOF/EOF semantics from the FC headers.
- Risks: version and MAC encoding are simple bit/byte manipulations, so callers must preserve host/network layout correctly; trailer is packed and likely used in DMA-facing code.
- Study notes: the `FC_FCOE_ENCAPS_ID`/`DECAPS_ID` macros show how FC IDs map into MAC addresses.
