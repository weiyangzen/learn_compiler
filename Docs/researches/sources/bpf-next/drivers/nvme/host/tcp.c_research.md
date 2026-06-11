# Research: sources/bpf-next/drivers/nvme/host/tcp.c

Source group: `group-002935-cd2c4fc43036`
Grouped report: `Docs/researches/groups/group-002935-cd2c4fc43036_research.md`

## `sources/bpf-next/drivers/nvme/host/tcp.c`
- Purpose: NVMe-oF TCP host transport implementation. It owns controller/queue lifecycle, TCP/TLS connection setup, blk-mq integration, PDU send/receive state machines, digest handling, timeout/error recovery, reconnect, and transport registration.
- Important symbols/configuration:
  - Module params: `so_priority`, `wq_unbound`, `tls_handshake_timeout` control socket priority, workqueue affinity strategy, and TLS timeout.
  - Core structs: `nvme_tcp_request` tracks one blk-mq request plus PDU/data-send state; `nvme_tcp_queue` wraps one TCP queue/socket and RX/TX state; `nvme_tcp_ctrl` owns queues, tag sets, controller state, reconnect/error work.
  - Queue/request flags and enums (`nvme_tcp_send_state`, `nvme_tcp_recv_state`, `NVME_TCP_Q_*`) drive the transport state machine.
  - Digest helpers (`nvme_tcp_hdgst`, `nvme_tcp_ddgst_update/final`, `nvme_tcp_verify_hdgst`) implement CRC32C-based header/data protection.
  - TLS path is gated by `CONFIG_NVME_TCP_TLS`; `nvme_tcp_start_tls` uses the kernel handshake/TLS APIs and stores negotiated `tls_pskid`.
- Dependencies:
  - Heavy use of NVMe core/fabrics helpers: `nvme_init_ctrl`, `nvmf_connect_*_queue`, `nvme_alloc_*_tag_set`, `nvme_complete_rq`, `nvme_change_ctrl_state`, `nvme_auth_*`.
  - Networking stack: kernel sockets, TCP callbacks, `read_sock`, `sock_sendmsg`, KTLS/TLS handshake APIs, busy-poll helpers.
  - Block layer: blk-mq tags, requests, bios, iterators, polling, timeout handling.
- Integration role:
  - `nvme_tcp_transport` exposes transport ops to the fabrics core; module init allocates `nvme_tcp_wq` and registers transport.
  - Admin queue setup (`nvme_tcp_configure_admin_queue`) establishes the initial controller connection, then I/O queues are allocated/configured separately.
  - Send path flows `nvme_tcp_queue_rq` -> `nvme_tcp_setup_cmd_pdu` -> request queueing -> `nvme_tcp_io_work` / `nvme_tcp_try_send*`.
  - Receive path is callback-driven (`nvme_tcp_data_ready`) and parses `rsp`, `c2h_data`, `r2t`, and termination PDUs, completing blk requests or triggering recovery.
- Risks / tricky areas:
  - Concurrency is subtle: request ownership moves between lockless llist, send list, socket callbacks, workqueue context, and blk completion; races are mitigated with `send_mutex`, `queue_lock`, and callback locking, but the control flow is dense.
  - RX parser assumes exact NVMe TCP header sizes for supported PDUs and treats mismatches as protocol errors; malformed peer behavior rapidly escalates to controller reset.
  - Queue teardown uses synchronous `__fput_sync` and memory-reclaim guards specifically to avoid reset/reconnect races and reclaim deadlocks; this is a fragile area to modify.
  - TLS/secure concatenation has a two-phase admin-queue flow and PSK revocation rules; reconnect/reset logic depends on `ctrl->tls_pskid` state remaining coherent.
- Study notes:
  - Read in layers: allocation/setup (`*_alloc_*`, `*_start_*`), TX state machine (`nvme_tcp_try_send*`), RX state machine (`nvme_tcp_recv_*`), then reset/reconnect paths.
  - The inline-data vs host-data SGL setup (`nvme_tcp_map_data`, `nvme_tcp_has_inline_data`) is key to understanding command capsule layout.
  - CPU affinity logic (`nvme_tcp_set_queue_io_cpu`) is transport-specific optimization rather than correctness-critical behavior.
