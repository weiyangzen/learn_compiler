# Research: sources/bpf-next/include/scsi/iscsi_proto.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/iscsi_proto.h`
- Purpose: protocol-level iSCSI RFC 3720 header and constant definitions for PDUs, opcodes, flags, serial-number arithmetic, and negotiated limits.
- Important symbols: generic `struct iscsi_hdr`; many concrete PDU structs (`iscsi_scsi_req`, `iscsi_scsi_rsp`, `iscsi_login_req/rsp`, `iscsi_logout/rsp`, `iscsi_data`, `iscsi_text`, `iscsi_tm`, etc.); serial arithmetic helpers `iscsi_sna_*`; opcode, flag, and status macros.
- Dependencies/integration: included by `iscsi_if.h` and transport/data-path code handling iSCSI framing.
- Risks: several fields are 24-bit or packed byte arrays, and there is another `ntoh24/hton24` macro family here; PDU interpretation is flag- and opcode-dependent, so partial parsing is error-prone.
- Study notes: this file is the wire ABI. Start with `struct iscsi_hdr`, opcode classes, and the login/data/scsi-command PDUs.
