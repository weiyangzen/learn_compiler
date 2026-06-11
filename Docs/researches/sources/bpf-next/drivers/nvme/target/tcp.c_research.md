# Research: sources/bpf-next/drivers/nvme/target/tcp.c

Source group: `group-002937-f11b9e3bde35`
Grouped report: `Docs/researches/groups/group-002937-f11b9e3bde35_research.md`

## `sources/bpf-next/drivers/nvme/target/tcp.c`
- Purpose: implements the NVMe-oF TCP target transport, including listener/accept handling, PDU parsing, inline or R2T-driven data transfers, digest verification, optional TLS handshake, and response scheduling over sockets.
- Important symbols/configuration: module params `so_priority`, `idle_poll_period_usecs`, and optionally `tls_handshake_timeout`; `struct nvmet_tcp_queue`, `nvmet_tcp_cmd`, `nvmet_tcp_port`; send-state and recv-state enums drive the PDU state machine; `nvmet_tcp_ops` registers the transport; major flow functions are `nvmet_tcp_try_recv_*`, `nvmet_tcp_try_send_*`, `nvmet_tcp_handle_icreq`, `nvmet_tcp_done_recv_pdu`, and `nvmet_tcp_queue_response`.
- Dependencies: kernel sockets/TCP, NVMe TCP protocol headers, CRC32C for header/data digests, TLS/handshake/keyring APIs under `CONFIG_NVME_TARGET_TCP_TLS`, and core target helpers from `nvmet.h`.
- Integration role: registers transport type `NVMF_TRTYPE_TCP`, accepts network connections per configured port, converts TCP PDUs into `nvmet_req` operations, and sends C2H data / R2T / response PDUs back through a queue-local workqueue model.
- Risks: the state machine is intricate. Receive/send progress is split across queue-global state and per-command state, with special handling for inline write data, digest trailer reads, and socket teardown races. The comment in `nvmet_tcp_socket_error` documents a real race around ICReq consumption and release scheduling. TLS has a probe path that peeks for cleartext ICReq before committing to handshake.
- Study notes: the cleanest way to study it is by phases: listener setup, ICReq negotiation, command receive/`nvmet_req_init`, data-in handling (`inline` vs `R2T`), and response send path. `nvmet_tcp_install_queue` is where queue depth becomes command pool size, and the digest helpers (`hdgst`/`ddgst`) are central to protocol correctness.
