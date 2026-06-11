# Research: sources/bpf-next/drivers/infiniband/ulp/srpt/ib_srpt.c

Source group: `group-002014-5923a5dc67d6`
Grouped report: `Docs/researches/groups/group-002014-5923a5dc67d6_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/srpt/ib_srpt.c`
Purpose: SRP target driver. It accepts SRP login over IB CM or RDMA CM, exposes target ports through target-core configfs, serves InfiniBand device-management MADs, parses incoming SRP IUs, performs RDMA read/write data movement, and queues SCSI target-core responses back to initiators.

Important symbols and configuration:
- Module params: `srp_max_req_size`, `srpt_srq_size`, `srpt_service_guid`.
- Global orchestration:
  - `srpt_client`: `ib_client` registration.
  - `srpt_dev_list` + `srpt_dev_lock`: live HCA inventory for configfs lookups.
  - `rdma_cm_port` / `rdma_cm_id`: optional RDMA/CM listener controlled through configfs.
  - per-size kmem-cache registry via `srpt_memory_caches`.
- Major functional areas:
  - MAD/discovery support: `srpt_refresh_port()`, `srpt_mad_recv_handler()`, `srpt_get_class_port_info()`, `srpt_get_iou()`, `srpt_get_ioc()`, `srpt_get_svc_entries()`.
  - Connection/session setup: `srpt_cm_req_recv()` validates `SRP_LOGIN_REQ`, allocates `srpt_rdma_ch`, QP/CQ/IO context rings, creates target-core session, sends login response/reject.
  - QP/channel lifecycle: `srpt_create_ch_ib()`, `srpt_init_ch_qp()`, `srpt_ch_qp_rtr()`, `srpt_ch_qp_rts()`, `srpt_disconnect_ch()`, `srpt_close_ch()`, `srpt_release_channel_work()`.
  - Request parsing/data movement: `srpt_get_desc_tbl()` parses direct/indirect/immediate descriptors; `srpt_alloc_rw_ctxs()` builds `rdma_rw_ctx` chains; `srpt_write_pending()` drives initiator-to-target RDMA reads.
  - Command processing: `srpt_handle_cmd()`, `srpt_handle_tsk_mgmt()`, `srpt_queue_response()`, `srpt_build_cmd_rsp()`, `srpt_build_tskmgmt_rsp()`.
  - Configfs fabric ops: `srpt_make_tport()`, `srpt_make_tpg()`, `srpt_enable_tpg()`, TPG attributes for RDMA size, response size, SQ size, SRQ usage, and discovery attribute `rdma_cm_port`.

Dependencies:
- Target core (`target_core_base.h`, `target_core_fabric.h`) for sessions, ACLs, TMRs, command execution.
- RDMA stack: verbs, CM, MAD, `rdma_rw_ctx`.
- SRP wire definitions from `<scsi/srp.h>` plus local `ib_dm_mad.h` / `ib_srpt.h`.

Integration role:
- This is the target-side peer of `ib_srp.c`.
- It bridges configfs-managed LIO target portals to SRP network endpoints and initiator sessions.
- It supports both InfiniBand CM service-ID login and IP/RDMA-CM login.

Risks:
- State machines are complex and partially distributed: channel states (`CH_*`), command states (`SRPT_STATE_*`), target-core lifetimes, and CM ownership must stay aligned.
- `srpt_cm_req_recv()` has many ownership-transfer branches for `cm_id`, session, rings, caches, and rejection cleanup; easy place for leaks/use-after-free.
- Backpressure behavior relies on `req_lim`, `sq_wr_avail`, and `cmd_wait_list`; incorrect accounting can deadlock or overrun queues.
- Immediate-data support depends on 512-byte buffer alignment and exact offset math.
- Toggling `use_srq` disables/enables ports and reconfigures shared receive resources under multiple mutexes; that path is operationally sensitive.
- MAD support intentionally tolerates failures when SR-IOV blocks device-management capabilities; discovery functionality may degrade without failing the whole driver.

Study notes:
- Read in this order: `srpt_cm_req_recv()`, `srpt_handle_new_iu()`, `srpt_queue_response()`, then configfs setup near `srpt_template`.
- `srpt_release_channel_work()` is the key teardown path.
- The file mixes transport, protocol, and target-core responsibilities; `ib_srpt.h` is essential to keep structure ownership straight.
