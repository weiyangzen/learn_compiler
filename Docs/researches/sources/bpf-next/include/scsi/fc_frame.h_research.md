# Research: sources/bpf-next/include/scsi/fc_frame.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/fc_frame.h`
- Purpose: generic `fc_frame` transport container and helper API for FC/FCoE frame allocation, metadata access, header parsing, and framing utilities.
- Important symbols: `struct fc_frame` wraps `sk_buff`; `struct fcoe_rcv_info` lives in `skb->cb`; macros like `fr_hdr`, `fr_len`, `fr_sof`, `fr_eof`, `fr_dev`, and `fr_crc` expose metadata; helpers cover 24-bit host/network conversion, frame allocation/free, payload/header access, CRC check, and FC header filling.
- Dependencies/integration: depends on skbuff/scatterlist/SCSI headers plus FC framing headers; used as the common message object across libfc and FCoE paths.
- Risks: many helpers assume the payload/header is linear and sufficiently long; `skb->cb` storage size is asserted but still a hard ABI with lower layers. There is a local `ntoh24/hton24` definition that overlaps conceptually with other headers.
- Study notes: this is the practical framing layer for libfc. Understand how `fr_cb(fp)` overlays `skb->cb` and how `fc_fill_fc_hdr()` populates `struct fc_frame_header`.
