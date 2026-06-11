# Research: sources/bpf-next/drivers/infiniband/ulp/srp/ib_srp.h

Source group: `group-002014-5923a5dc67d6`
Grouped report: `Docs/researches/groups/group-002014-5923a5dc67d6_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/srp/ib_srp.h`
Purpose: shared type/constant header for the SRP initiator. It defines queue sizing, protocol-related limits, channel/target state enums, and the in-memory layout of all hot-path objects.

Important symbols and configuration:
- Queue and IU constants: `SRP_DEFAULT_QUEUE_SIZE`, `SRP_DEFAULT_CMD_SQ_SIZE`, `SRP_MAX_PAGES_PER_MR`, `SRP_MAX_ADD_CDB_LEN`, `SRP_IMM_DATA_OFFSET`.
- Target/channel lifecycle enums: `srp_target_state`, `srp_iu_type`.
- Core structs:
  - `srp_device`: PD, page size/mask, FR capability.
  - `srp_host`: per-local-port target list and add-target serialization.
  - `srp_target_port`: remote target identity, SCSI host, channel array, transport mode, runtime tuning.
  - `srp_rdma_ch`: hot-path request credits plus CM/QP/CQ state.
  - `srp_request`: per-command mapping state including FR descriptors and indirect table DMA address.
  - `srp_fr_pool`, `srp_map_state`: FR and mapping helpers.

Dependencies:
- SCSI types, RDMA verbs/CM/SA, scatterlists, Linux list/mutex primitives.

Integration role:
- Establishes the memory and state model used by `ib_srp.c`.
- Encodes cacheline intent: `srp_rdma_ch` and `srp_target_port` place hot-path fields first and annotate cacheline alignment.

Risks:
- Many fields are accessed from IRQ/completion and process context; comments identify hot-path grouping but not all locking rules.
- Wire-format-related constants (`SRP_IMM_DATA_OFFSET`, queue-size reservations) are easy to break if struct sizes or protocol assumptions change.

Study notes:
- Use this file as the index for ownership: which fields are per-device, per-port, per-target, per-channel, per-command.
- The comments are high-signal and explain why several layout choices matter for performance and correctness.
