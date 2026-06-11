# Research: sources/bpf-next/drivers/infiniband/ulp/isert/ib_isert.c

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/isert/ib_isert.c`
- Purpose: iSER target transport implementation for LIO/`iscsit`. It handles listener setup, RDMA accept/connect/disconnect, login negotiation, RX/TX buffer management, iSCSI opcode dispatch, RDMA READ/WRITE data movement, response generation, statistics-neutral cleanup, and transport registration.
- Important symbols/configuration: module params `debug_level` and `sg_tablesize`; transport vtable `iser_target_transport`; lifecycle helpers `isert_setup_np()`, `isert_accept_np()`, `isert_wait_conn()`, `isert_free_conn()`; data path helpers `isert_rx_opcode()`, `isert_put_response()`, `isert_put_datain()`, `isert_get_dataout()`, `isert_rdma_rw_ctx_post()`.
- Dependencies: deep coupling with target core and `iscsit` (`iscsit_setup_scsi_cmd`, `iscsit_process_scsi_cmd`, `target_execute_cmd`, `transport_generic_free_cmd`, `iscsit_register_transport`) plus RDMA CM, CQ pool, and `rdma_rw_ctx` helpers.
- Integration role: this is the target-side counterpart to iSER initiator code, translating received iSER/iSCSI PDUs into `iscsit_cmd` state machines and using RDMA READ/WRITE to move payloads directly between initiator memory and target scatterlists. Login handling uses dedicated buffers, then full-feature phase switches to a posted receive ring.
- Risks and study notes: state handling is complex (`INIT`, `UP`, `BOUND`, `FULL_FEATURE`, `TERMINATING`, `DOWN`) and spread across CM callbacks, login path, and LIO teardown hooks. Several comments mark unsupported or fragile cases, especially unsolicited non-page-aligned data-out and missing retries for failed `isert_put_response()`. Device removal is special: the CM callback waits on `rem_wait`, frees after state goes `DOWN`, and may bypass normal kref freeing.
