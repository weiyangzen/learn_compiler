# Research: sources/bpf-next/drivers/infiniband/ulp/iser/iser_verbs.c

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/iser/iser_verbs.c`
- Purpose: RDMA CM/verbs control plane for the initiator. It manages shared device resources, connection QP/CQ setup, fastreg pool allocation, CM event handling, endpoint connection establishment, teardown, receive posting, send posting, and PI error reporting.
- Important symbols/configuration: `iser_create_device_ib_res()`, `iser_create_ib_conn_res()`, `iser_device_find_by_ib_device()`, `iser_connect()`, `iser_cma_handler()`, `iser_post_recvl()`, `iser_post_recvm()`, `iser_post_send()`, `iser_check_task_pi_status()`, `iser_err_comp()`.
- Dependencies: RDMA CM (`rdma_create_id`, `rdma_resolve_addr`, `rdma_connect_locked`, `rdma_disconnect`) and verbs pool/QP/MR APIs. Shares global `ig` device/conn lists with `iscsi_iser.c`.
- Integration role: converts resolved CM IDs into reusable `iser_device` instances, sizes QPs from hardware caps, negotiates remote invalidation capability via private data, and completes `up_completion`/`ib_completion` used by higher-level lifecycle code.
- Risks and study notes: there are many state transitions (`INIT`/`PENDING`/`UP`/`TERMINATING`/`DOWN`) guarded by `state_mutex`; study CM callbacks and `iser_conn_terminate()` together because disconnect and device-removal paths intentionally overlap. `iser_connect()` only adds the connection to `ig.connlist` after successful start, so failure cleanup happens via direct `iser_conn_release()`.
