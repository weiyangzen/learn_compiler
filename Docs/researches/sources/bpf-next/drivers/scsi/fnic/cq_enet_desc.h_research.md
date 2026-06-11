# Research: sources/bpf-next/drivers/scsi/fnic/cq_enet_desc.h

Source group: `group-003202-2dd4e697b37f`
Grouped report: `Docs/researches/groups/group-003202-2dd4e697b37f_research.md`

## `sources/bpf-next/drivers/scsi/fnic/cq_enet_desc.h`
Defines 16-byte Ethernet completion queue descriptor layouts and decode helpers for FNIC receive/work-queue completions.

- Purpose: maps hardware CQ entries into software-visible fields for Ethernet TX completion (`struct cq_enet_wq_desc`) and RX completion (`struct cq_enet_rq_desc`).
- Important symbols: `CQ_ENET_RQ_DESC_*` masks/flags split packed `u16` fields into ingress-port, FCoE, SOP/EOP, RSS type/hash, checksum status, bytes-written, VLAN stripped, truncation, FCoE SOF/EOF, and L3/L4 protocol bits.
- Core helper: `cq_enet_rq_desc_dec()` converts little-endian packed fields with `le16_to_cpu`/`le32_to_cpu`, delegates common CQ decode to `cq_desc_dec()`, then conditionally interprets `checksum_fcoe` either as FCoE metadata or regular checksum.
- Dependencies: `cq_desc.h` for base CQ layout and `CQ_DESC_Q_NUM_BITS`; Linux endian helpers/types.
- Integration role: low-level ABI boundary between NIC/FNIC hardware completions and higher receive-path logic.
- Risks: bitfield interpretation is manual and tightly coupled to firmware format; the FCoE path mixes raw little-endian access and shifted field extraction, so any layout change would silently corrupt parsing.
- Study notes: treat this as hardware contract code; the meaning of `packet_error` is actually derived from `TRUNCATED`, not a generic error bit.
