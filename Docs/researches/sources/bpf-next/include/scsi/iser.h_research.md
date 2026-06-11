# Research: sources/bpf-next/include/scsi/iser.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/iser.h`
- Purpose: minimal iSER wire-header definitions layered over iSCSI control PDUs.
- Important symbols: capability/usage flags (`ISER_ZBVA_NOT_SUP`, `ISER_SEND_W_INV_NOT_SUP`, etc.), control opcodes (`ISCSI_CTRL`, `ISER_HELLO`, `ISER_HELLORPLY`), `struct iser_cm_hdr`, and `struct iser_ctrl`.
- Dependencies/integration: complements `iscsi_proto.h` in RDMA-backed iSCSI transports.
- Risks: this header is tiny but wire-facing; the `iser_ctrl` header carries remote STag/VA pairs, so field interpretation errors are serious.
- Study notes: the key distinction is between the connection-management hello header and the per-PDU control header carrying RDMA read/write placement info.
