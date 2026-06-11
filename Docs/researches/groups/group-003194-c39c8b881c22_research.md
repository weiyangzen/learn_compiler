## `sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/cxgb4i.c`
Purpose: Chelsio T4/T5/T6-specific iSCSI offload driver entrypoint. It binds the generic `libcxgbi` iSCSI/TCP machinery to cxgb4 firmware/CPL messaging, registers as a cxgb4 ULD, exposes an `iscsi_transport`, and manages active open/close/abort, RX/TX work requests, DDP pagepod writes, and adapter lifecycle.

Important symbols/configuration:
- Module params: `dbg_level`, `cxgb4i_rcv_win`, `cxgb4i_snd_win`, `cxgb4i_rx_credit_thres`, `cxgb4i_max_connect`, `cxgb4i_sport_base`.
- Driver registration objects: `cxgb4i_uld_info`, `cxgb4i_host_template`, `cxgb4i_iscsi_transport`.
- Core per-connection transmit helpers: `send_act_open_req{,6}()`, `send_close_req()`, `send_abort_req()`, `send_rx_credits()`, `send_tx_flowc_wr()`, `push_tx_frames()`.
- RX CPL dispatch table: `cxgb4i_cplhandlers[]` with handlers for establish/open reply/close/abort/ack/iscsi/DDP/completion events.
- DDP setup path: `cxgb4i_ddp_init()`, `ddp_set_map()`, `ddp_ppod_write_idata()`, `ddp_setup_conn_pgidx()`, `ddp_setup_conn_digest()`.

Dependencies:
- cxgb4 firmware and transport headers: `t4_regs.h`, `t4_msg.h`, `t4fw_api.h`, `cxgb4.h`, `cxgb4_uld.h`, `l2t.h`, `clip_tbl.h`.
- Generic iSCSI common layer from `../libcxgbi.h`.
- Linux SCSI/iSCSI transport and TCP/IP stack.
- Optional DCB path under `CONFIG_CHELSIO_T4_DCB`.

Integration role:
- `t4_uld_add()` creates a `cxgbi_device`, copies `cxgb4_lld_info`, enables DDP/ISO features based on firmware and memory config, initializes host/connection limits, and registers HBAs.
- `t4_uld_rx_handler()` converts CPL responses into `skb`s and dispatches by opcode.
- `cxgb4i_ofld_init()` wires cxgb4-specific callbacks into `struct cxgbi_device`, so `libcxgbi` can drive connection open/close, TX, RX credits, and CPL allocation without knowing Chelsio details.
- Module init/exit register/unregister the cxgb4 ULD and iSCSI transport.

Risks:
- State/refcount handling is delicate: ATID/TID ownership, module refcounts (`try_module_get`/`module_put`), L2T references, and `csk` refcounts all interact across async CPL callbacks.
- `push_tx_frames()` mutates WR credits, completion requests, ISO framing, and `snd_nxt`; bugs here would corrupt offload queue accounting.
- Multiple blocking waits exist indirectly via `wait_for_completion()` in digest/page-size setup replies; no timeout is visible.
- RX path is strict about sequence/PDU length matching and aborts aggressively on unexpected CPLs; this is robust but potentially unforgiving under malformed or reordered inputs.

Study notes:
- Read this file as the hardware/CPL half of the stack; pair it with `libcxgbi.c` for generic socket/session logic.
- The active-open code has per-chip request layouts (`t4`, `t5`, `t6`) and is a good map of firmware ABI differences.
- ISO support is gated by firmware version and adapter memory mode; data path handling branches on `SKCBF_TX_ISO` throughout TX assembly.

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/cxgb4i.h`
Purpose: Small cxgb4i-local header defining queue/connection limits and transmit headroom requirements.

Important symbols/configuration:
- `CXGB4I_SCSI_HOST_QDEPTH`, `CXGB4I_MAX_CONN`, `CXGB4I_MAX_TARGET`, `CXGB4I_MAX_LUN`.
- `CXGB4I_TX_HEADER_LEN`: required skb TX headroom for a Chelsio offload WR plus opaque SGE metadata.
- `T5_ISS_VALID`: chip-specific bit used when building T5/T6 active-open requests.

Dependencies:
- Relies on firmware/CPL structure sizes such as `struct fw_ofld_tx_data_wr` and `struct sge_opaque_hdr` being visible from cxgb4 headers.

Integration role:
- Supplies constants consumed by `cxgb4i.c` when sizing host queues, per-adapter limits, and skb reservations.

Risks:
- `CXGB4I_TX_HEADER_LEN` is effectively a binary-interface assumption between this driver and the firmware/SGE layout; structure size drift would affect skb headroom correctness.

Study notes:
- This header is intentionally minimal; most reusable interfaces live in `libcxgbi.h`.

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

## `sources/bpf-next/drivers/scsi/cxgbi/libcxgbi.h`
Purpose: Shared public header for the cxgbi library and hardware-specific drivers. It defines debug helpers, core state/data structures, skb control-block layout, device callback ABI, task/DDP/ISO metadata, and exported function prototypes.

Important symbols/configuration:
- Debug/trace helpers: `enum cxgbi_dbg_flag`, `log_debug`, `pr_info_ipaddr`.
- Payload sizing and ULP constants: `SKB_TX_ISCSI_PDU_HEADER_MAX`, `ISCSI_PDU_NONPAYLOAD_LEN`, `ULP2_MODE_ISCSI`, `ULP2_MAX_PDU_PAYLOAD`, `CXGBI_MAX_ISO_DATA_IN_SKB`, `cxgbi_ulp_extra_len()`.
- Core state types: `struct cxgbi_sock`, `enum cxgbi_sock_states`, `enum cxgbi_sock_flags`.
- skb-private metadata ABI: `struct cxgbi_skb_cb`, RX/TX substructures, `enum cxgbi_skcb_flags`, and accessor macros like `cxgbi_skcb_rx_pdulen()` / `cxgbi_skcb_tx_ulp_mode()`.
- Device abstraction: `struct cxgbi_device` and its hardware callback table (`csk_ddp_*`, `csk_send_*`, `csk_init_act_open`, etc.).
- Session/task metadata: `struct cxgbi_conn`, `struct cxgbi_endpoint`, `struct cxgbi_task_data`, `struct cxgbi_iso_info`.

Dependencies:
- Linux net/scsi/skbuff headers and `libcxgb_ppm.h`.
- The header assumes consumers share the same understanding of `skb->cb` layout and `MAX_SKB_FRAGS`.

Integration role:
- Defines the ABI between `libcxgbi.c` and chip-specific drivers like `cxgb4i.c`.
- Centralizes inline helpers for refcounting, WR queue bookkeeping, state/flag mutation, and WR skb allocation.

Risks:
- `struct cxgbi_skb_cb` consumes `skb->cb`; any other subsystem using the same skb must respect this layout.
- `struct cxgbi_device` is callback-heavy; partially initialized instances would fail in opaque ways.
- Many correctness properties are encoded as inline helpers/macros rather than types, so misuse is easy if new callers bypass them.

Study notes:
- This header is the quickest way to understand object ownership: `cxgbi_device` owns ports/HBAs and hardware hooks; `cxgbi_sock` is the transport endpoint; `cxgbi_task_data` is per-iSCSI-task TX/DDP state.
- The WR pending list (`wr_pending_head/tail` plus `skb->csum` credits) is a custom mini-queue worth tracing before reading TX ack logic.
