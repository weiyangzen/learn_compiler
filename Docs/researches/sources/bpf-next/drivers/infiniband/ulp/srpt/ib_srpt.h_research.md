# Research: sources/bpf-next/drivers/infiniband/ulp/srpt/ib_srpt.h

Source group: `group-002014-5923a5dc67d6`
Grouped report: `Docs/researches/groups/group-002014-5923a5dc67d6_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/srpt/ib_srpt.h`
Purpose: shared constants, state enums, and structures for the SRP target driver.

Important symbols and configuration:
- SRP target protocol constants missing from generic `scsi/srp.h`: `SRP_PROTOCOL`, `SRP_IO_SUBCLASS`, capability bits, task-management status codes, task attribute values.
- Queue/message sizing constants: `DEF_SRPT_SQ_SIZE`, `MAX_SRPT_RQ_SIZE`, `DEFAULT_MAX_REQ_SIZE`, `DEFAULT_MAX_RSP_SIZE`, `DEFAULT_MAX_RDMA_SIZE`.
- State enums:
  - `srpt_command_state` for command lifecycle.
  - `rdma_ch_state` for connection lifecycle.
- Core structs:
  - `srpt_send_ioctx`, `srpt_recv_ioctx`, `srpt_rw_ctx`.
  - `srpt_rdma_ch` for per-session channel state.
  - `srpt_nexus` for I_T nexus identity.
  - `srpt_port`, `srpt_port_id`, `srpt_tpg`, `srpt_device`.

Dependencies:
- RDMA verbs/CM/RW helpers, SRP wire definitions, target-core types.

Integration role:
- Encodes the SRPT driver’s object model and sizing policy used throughout `ib_srpt.c`.
- Links transport-layer objects to target-core objects (`se_cmd`, `se_session`, `se_portal_group`, `se_wwn`).

Risks:
- Several comments document required sequencing and ownership; violating them would break teardown or command completion.
- Many limits are ABI/protocol derived (`MIN_MAX_REQ_SIZE`, `SRP_MAX_IMM_DATA_OFFSET`, `MIN_MAX_RSP_SIZE`) and should not be adjusted casually.

Study notes:
- This is the map for understanding `ib_srpt.c`.
- Pay attention to which fields are atomic, RCU-protected, mutex-protected, or only safe in CQ context.
