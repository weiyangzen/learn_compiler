# Research: sources/bpf-next/include/scsi/srp.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/scsi/srp.h`
Defines the wire-format ABI for SRP (SCSI RDMA Protocol) IUs. Core symbols are opcode enums (`SRP_LOGIN_REQ`, `SRP_CMD`, `SRP_RSP`), descriptor format enums, task-management codes, and packed protocol structs such as `srp_login_req`, `srp_cmd`, `srp_rsp`, and `srp_aer_req`. It depends on `<linux/types.h>` and `struct scsi_lun` from `<scsi/scsi.h>`.

Integration role is protocol serialization/deserialization for SRP initiator/target drivers. The packed/aligned descriptors (`srp_indirect_buf`, packed `tag` fields in responses) are ABI-critical and reflect exact standard offsets. Risk points are endianness (`__be*`), flexible-array payload parsing, and layout sensitivity on 64-bit builds. Study note: the comments explicitly document why several structs must be packed, which is the main correctness constraint here.
