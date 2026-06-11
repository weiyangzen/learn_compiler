# Research: sources/bpf-next/drivers/infiniband/ulp/iser/iscsi_iser.c

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/iser/iscsi_iser.c`
- Purpose: top-level iSER initiator transport glue between libiscsi/SCSI and lower iSER RDMA code. It owns module parameters, `iscsi_transport` registration, session/connection lifecycle, task init/xmit/cleanup, and endpoint connect/poll/disconnect entry points.
- Important symbols/configuration: `iscsi_iser_transport`, `iscsi_iser_sht`, global `ig`, `release_wq`, `unbind_iser_conn_mutex`; tunables `debug_level`, `max_lun`, `max_sectors`, `always_register`, `pi_enable`. `iscsi_iser_set()` rejects zero/non-numeric values for size params.
- Dependencies: heavy use of libiscsi/libscsi (`iscsi_conn_*`, `iscsi_session_*`, `iscsi_complete_pdu`, `iscsi_host_*`) plus RDMA-facing helpers declared in `iscsi_iser.h` such as `iser_connect`, `iser_send_command`, `iser_alloc_rx_descriptors`, `iser_check_task_pi_status`.
- Integration role: validates negotiated iSCSI params against iSER constraints (no digests/markers), binds userspace-provided endpoint handles to `iser_conn`, sizes `Scsi_Host` from RDMA device limits, maps task headers for DMA, and forwards completions/errors back into libiscsi via `iscsi_iser_recv()` and `iscsi_conn_failure()`.
- Risks and study notes: teardown races are a major concern; multiple comments note protection via `state_mutex`, `stop_completion`, and `unbind_iser_conn_mutex`, but cleanup still depends on `device` not already being nulled. `iscsi_iser_ep_disconnect()` frees immediately for unbound conns but defers bound-conn release via workqueue. `iser_exit()` forcibly releases leftover conns if `ig.connlist` is non-empty, which is a useful place to study shutdown assumptions.
