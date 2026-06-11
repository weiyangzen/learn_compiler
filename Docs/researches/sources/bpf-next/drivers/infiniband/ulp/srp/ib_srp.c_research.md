# Research: sources/bpf-next/drivers/infiniband/ulp/srp/ib_srp.c

Source group: `group-002014-5923a5dc67d6`
Grouped report: `Docs/researches/groups/group-002014-5923a5dc67d6_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/srp/ib_srp.c`
Purpose: SRP initiator driver over InfiniBand/RDMA. It binds as an `ib_client`, exposes per-port sysfs class devices for target creation, creates SCSI hosts, connects initiator channels, maps SCSI I/O into SRP IUs, and handles reconnect / teardown / transport errors.

Important symbols and configuration:
- Module params tune request sizing and transport behavior: `cmd_sg_entries`, `indirect_sg_entries`, `allow_ext_sg`, `register_always`, `never_register`, `use_imm_data`, `max_imm_data`, `ch_count`, reconnect timers via `srp_tmo_ops`.
- Core object graph: `srp_device` (HCA-wide PD/MR capabilities), `srp_host` (local IB port), `srp_target_port` (remote target), `srp_rdma_ch` (per-channel QP/CQ/CM state), `srp_request` (per-SCSI command private state).
- Connection setup path: `srp_add_one()` -> `srp_add_port()` -> sysfs `add_target_store()` -> `srp_parse_options()` -> `srp_new_cm_id()` / `srp_create_ch_ib()` / `srp_connect_ch()` -> `srp_add_target()`.
- Data path: `srp_queuecommand()` builds `SRP_CMD`, `srp_map_data()` chooses immediate/direct/indirect descriptors, `srp_post_send()` transmits, `srp_recv_done()` dispatches `SRP_RSP` / credit / AER handling.
- Memory registration path: FR pool helpers `srp_create_fr_pool()`, `srp_fr_pool_get/put()`, `srp_map_finish_fr()`; fallback direct/global-RKey logic when possible.

Dependencies:
- Linux SCSI midlayer and SRP transport (`scsi_transport_srp.h`, `srp_attach_transport()`).
- RDMA stack: IB verbs, IB CM, RDMA CM, SA path queries, DMA mapping APIs.
- Kernel workqueues/completions/spinlocks for async connection and error handling.

Integration role:
- This is the initiator-side bridge between block/SCSI requests and SRP wire protocol.
- It also exposes operational control via sysfs: `add_target`, host attributes (`id_ext`, `ioc_guid`, `req_lim`, `ch_count`, etc.).
- Reconnect/error integration is wired into `srp_function_template` (`reconnect`, `rport_delete`, `terminate_rport_io`).

Risks:
- Concurrency is dense: `req_lim`, `free_tx`, `req->scmnd`, reconnect, removal, and CQ callbacks must stay consistent.
- FR pool exhaustion and `ib_post_send()` failures can degrade to `QUEUE_FULL`/I/O failure; `mr_per_cmd` sizing is critical.
- Dual IB/CM vs RDMA/CM logic duplicates state transitions and redirect/reject handling.
- Target teardown races are explicitly guarded (`target->state`, `ch->target = NULL`, remove workqueue), which signals prior bug pressure here.
- Descriptor/mapping correctness is subtle: immediate-data sizing, indirect table registration, global-RKey use, and DMA sync ordering are all protocol- and HCA-sensitive.

Study notes:
- Read this with `ib_srp.h` and `<scsi/srp.h>`; many invariants are encoded in the struct layout and SRP opcode formats.
- Follow three main flows first: `add_target_store()`, `srp_queuecommand()`, and `srp_rport_reconnect()`.
- The `BUILD_BUG_ON()` checks in module init show the ABI-sensitive wire structs this file assumes.
