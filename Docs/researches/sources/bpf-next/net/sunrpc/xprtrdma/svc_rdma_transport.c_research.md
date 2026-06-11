# Research: sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_transport.c

Source group: `group-004147-2e8f4d026aa8`
Grouped report: `Docs/researches/groups/group-004147-2e8f4d026aa8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_transport.c`
- Purpose: server transport class implementation: listener creation, connection acceptance, CM/QP setup, endpoint teardown, and integration with the generic `svc_xprt` switch.
- Important symbols/configuration:
  - `svc_rdma_ops` and `svc_rdma_class` register the service transport.
  - `svc_rdma_create_xprt()` initializes `svcxprt_rdma`, queues, locks, waitqueues, and congestion-control flag.
  - `svc_rdma_create_listen_id()` and `svc_rdma_listen_handler()` manage listening RDMA CM IDs.
  - `handle_connect_req()` builds a child transport from `RDMA_CM_EVENT_CONNECT_REQUEST`.
  - `svc_rdma_accept()` performs the heavy connection setup: PD/CQ/QP allocation, resource sizing, receive posting, and `rdma_accept()`.
  - `svc_rdma_free()` drains queues/work and releases QP/CQ/PD/CM resources.
- Dependencies:
  - RDMA CM and verbs, SUNRPC service transport core, notification hooks (`rpcrdma_rn_register`), and all send/recv/rw helper modules.
  - Configuration globals from `svc_rdma.c`: `svcrdma_max_req_size`, `svcrdma_max_requests`, `svcrdma_ord`, etc.
- Integration role:
  - Owns connection-level server resource sizing and lifetime.
  - Binds the recv/send paths from sibling files into the service transport interface (`xpo_recvfrom`, `xpo_sendto`, `xpo_result_payload`, `xpo_release_ctxt`).
- Risks / constraints:
  - `svc_rdma_accept()` has a long failure path with mixed CM/QP/CQ/PD teardown; resource ordering matters.
  - Resource sizing is device-capability-dependent and truncates user-configured maxima.
  - `svc_rdma_has_wspace()` is intentionally approximate: any waiters imply no write space.
  - Listener `ADDR_CHANGE` handling replaces the listener CM ID and asks the caller to destroy the old one.
- Study notes:
  - Start with `svc_rdma_accept()` to understand how server endpoints are provisioned.
  - Then map the ops table to the concrete datapath files: recvfrom, sendto, result payload, release ctxt.
