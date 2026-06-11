# Research: sources/bpf-next/drivers/scsi/snic/wq_enet_desc.h

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/snic/wq_enet_desc.h`
- Purpose: defines the on-ring Ethernet work-queue descriptor format and its bitfield pack/unpack helpers.
- Important symbols: `struct wq_enet_desc` is a 16-byte descriptor; bit macros define field widths/shifts for length, MSS, header length, offload mode, EOP, CQ entry, FCoE encapsulation, VLAN insertion; `wq_enet_desc_enc()` and `wq_enet_desc_dec()` are the ABI helpers.
- Dependencies: assumes endian conversion helpers like `cpu_to_le16()`/`le16_to_cpu()` are available from includers.
- Integration role: queue producers fill hardware descriptors through `wq_enet_desc_enc()`, while debug or software parsing paths can decode them with `wq_enet_desc_dec()`.
- Risks: helpers mask fields but do not reject overflow; bad caller values silently truncate. Bit-packing order is hardware ABI and must remain stable.
- Study notes: offload modes distinguish checksum vs TSO paths; `mss_loopback` and `header_length_flags` each multiplex unrelated fields into one 16-bit word.
