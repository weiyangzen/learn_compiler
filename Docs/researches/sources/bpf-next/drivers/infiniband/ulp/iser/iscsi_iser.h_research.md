# Research: sources/bpf-next/drivers/infiniband/ulp/iser/iscsi_iser.h

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/iser/iscsi_iser.h`
- Purpose: shared internal header for the iSER initiator, defining protocol constants, logging macros, connection/task state enums, descriptor layouts, and cross-file function prototypes.
- Important symbols/configuration: size/queue macros such as `ISER_DEF_MAX_SECTORS`, `ISCSI_ISER_DEF_SG_TABLESIZE`, `ISER_QP_MAX_REQ_DTOS`, `ISER_HEADERS_LEN`, `ISER_RX_PAYLOAD_SIZE`; state enums `iser_conn_state`, `iser_task_status`, `iser_data_dir`; core structs `iser_tx_desc`, `iser_rx_desc`, `iser_conn`, `iscsi_iser_task`, `iser_global`.
- Dependencies: Linux SCSI/libiscsi, `scsi/iser.h` protocol headers, RDMA CM and verbs. Many structs embed RDMA objects directly (`ib_sge`, `ib_reg_wr`, `ib_send_wr`, `ib_cqe`, `ib_mr`), so ABI/layout correctness matters.
- Integration role: establishes the contract across `iscsi_iser.c`, `iser_initiator.c`, `iser_memory.c`, and `iser_verbs.c`; global knobs `iser_pi_enable`, `iser_max_sectors`, `iser_always_reg` are declared here and consumed in multiple files.
- Risks and study notes: descriptor structs are mixed protocol/DMA/control-block storage, so field order and size assumptions are important. `iser_rx_desc` is `__packed` and its pad size is computed from several embedded types; that is worth checking against alignment-sensitive code paths.
