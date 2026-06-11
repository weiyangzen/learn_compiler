# Research: sources/bpf-next/include/uapi/scsi/scsi_bsg_ufs.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/scsi/scsi_bsg_ufs.h`
- Purpose: BSG UAPI for UFS transport operations, especially UIC commands and authenticated RPMB commands using UPIU request/response layouts.
- Important symbols/config: `enum ufs_bsg_msg_code`; RPMB op enum `ufs_rpmb_op_type`; central wire structs `utp_upiu_header`, `utp_upiu_query`, `utp_upiu_query_v4_0`, `utp_upiu_cmd`, `utp_upiu_req`; RPMB metadata/extended-header structs `ufs_arpmb_meta`, `ufs_ehs`; BSG envelopes `ufs_bsg_request`, `ufs_bsg_reply`, `ufs_rpmb_request`, `ufs_rpmb_reply`.
- Dependencies: `<asm/byteorder.h>` and `<linux/types.h>`. Endianness-sensitive bitfields in `utp_upiu_header` are compiled differently for big- vs little-endian targets.
- Integration role: precise userspace/kernel ABI for issuing UFS protocol transactions through `sg_io_v4`/BSG, including security-sensitive RPMB flows where the EHS metadata and MAC fields must match hardware expectations.
- Risks: endian-conditioned bitfield layout in `utp_upiu_header` is critical ABI surface. `struct utp_upiu_req` uses the same union type for query and UIC command storage, so interpretation depends entirely on transaction code. Several structs are packed; any manual serialization must preserve exact byte layout.
- Study notes: distinguish three nested layers: generic BSG request, embedded UPIU request, optional RPMB EHS wrapper. For UFS 4.0, `utp_upiu_query_v4_0` shows the spec’s expanded OSF fields.
