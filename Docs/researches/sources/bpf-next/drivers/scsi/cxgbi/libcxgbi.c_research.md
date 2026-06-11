# Research: sources/bpf-next/drivers/scsi/cxgbi/libcxgbi.c

Source group: `group-003194-c39c8b881c22`
Grouped report: `Docs/researches/groups/group-003194-c39c8b881c22_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/libcxgbi.c`
Purpose: Generic Chelsio iSCSI library shared by offload drivers. It owns `cxgbi_device`/`cxgbi_sock` lifecycle, source-port allocation, route/device selection, endpoint/session/connection plumbing into libiscsi/libiscsi_tcp, DDP tag/pagepod management, TX PDU construction, RX PDU parsing, and cleanup.

Important symbols/configuration:
- Global device registries: `cdev_list`, `cdev_rcu_list` with mutex/RCU lookup helpers.
- Device/HBA management: `cxgbi_device_register()`, `cxgbi_device_unregister()`, `cxgbi_hbas_add()`, `cxgbi_hbas_remove()`, `cxgbi_device_portmap_create()`.
- Route and endpoint creation: `cxgbi_check_route()`, `cxgbi_check_route6()`, `cxgbi_ep_connect()`, `cxgbi_ep_disconnect()`.
- Socket lifecycle: `cxgbi_sock_create()`, `cxgbi_sock_established()`, `cxgbi_sock_closed()`, `cxgbi_sock_rcv_*()` helpers, `cxgbi_sock_rcv_wr_ack()`.
- DDP/tag path: `cxgbi_ddp_ppm_setup()`, `cxgbi_ddp_reserve()`, `task_reserve_itt()`, `task_release_itt()`, `cxgbi_parse_pdu_itt()`, `cxgbi_ddp_set_one_ppod()`.
- TX/RX PDU path: `cxgbi_conn_alloc_pdu()`, `cxgbi_conn_init_pdu()`, `cxgbi_conn_xmit_pdu()`, `cxgbi_conn_pdu_ready()`.
- Transport/session/param hooks: `cxgbi_create_session()`, `cxgbi_create_conn()`, `cxgbi_bind_conn()`, `cxgbi_set_conn_param()`, `cxgbi_get_host_param()`, `cxgbi_attr_is_visible()`.

Dependencies:
- Linux networking (`dst`, routing, IPv6, neighbors, VLAN), SCSI/libiscsi/libiscsi_tcp, DMA/scatterlist APIs.
- `libcxgb_ppm.h` for pagepod/DDP tag manager.
- Driver-specific callbacks stored in `struct cxgbi_device`; this file does not know hardware details directly.

Integration role:
- This is the common contract layer: hardware drivers populate function pointers on `struct cxgbi_device`, then libiscsi calls into this library through the exported transport hooks.
- TX flow: libiscsi task -> `cxgbi_conn_alloc_pdu()` -> `cxgbi_conn_init_pdu()` -> `cxgbi_conn_xmit_pdu()` -> driver `csk_push_tx_frames`.
- RX flow: hardware handler queues skbs and marks status -> `cxgbi_conn_pdu_ready()` feeds them into `iscsi_tcp_recv_skb()`.
- DDP flow: reserve ppods/tags before transmit, optionally write pagepods through offload queues, decode returned ITTs back to software task IDs/ages.

Risks:
- Concurrency is nontrivial: list membership uses mutex+RCU, sockets use spinlocks plus callback rwlock, and endpoint teardown races with RX/TX callbacks.
- `cxgbi_sock_closed()` releases multiple resource classes in one path: source port, route dst, hardware resources, user callbacks, and final refcount.
- DDP requires strict SG alignment (`cxgbi_ddp_sgl_check()`); misaligned buffers silently fall back to non-DDP.
- `cxgbi_conn_init_pdu()` can switch between page frags and linear copy depending on fragment pressure/padding, so performance and memory behavior vary sharply with SG layout.
- Padding uses a module-global zeroed `rsvd_page`; this is efficient but another shared lifetime dependency.

Study notes:
- `struct cxgbi_device` function pointers in the header are the key abstraction boundary; read those first, then follow how this file calls them.
- The ITT/tag path matters for correctness: software task ID and session age are packed into tags, then optionally wrapped by the PPM for DDP.
- ISO transmit support is largely prepared here (`cxgbi_prep_iso_info()`, large multi-PDU skb construction) and finalized by the hardware-specific file.
