# Research: sources/bpf-next/net/sunrpc/xprtrdma/transport.c

Source group: `group-004147-2e8f4d026aa8`
Grouped report: `Docs/researches/groups/group-004147-2e8f4d026aa8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/transport.c`
- Purpose: client transport-class implementation for SUNRPC over RDMA. It exposes `rpc_xprt_ops`, module registration, tunables, address formatting, slot/buffer allocation, connect/disconnect, send_request, and stats.
- Important symbols/configuration:
  - Tunables: `xprt_rdma_slot_table_entries`, `xprt_rdma_max_inline_read`, `xprt_rdma_max_inline_write`, `xprt_rdma_memreg_strategy`, `xprt_rdma_pad_optimize`.
  - `xprt_setup_rdma()` allocates `rpcrdma_xprt`, formats addresses, creates buffer pools, initializes delayed connect worker, and sets `max_payload`.
  - `xprt_rdma_connect_worker()` runs `rpcrdma_xprt_connect()` asynchronously and wakes pending tasks.
  - Request/resource hooks: `xprt_rdma_alloc_slot()`, `xprt_rdma_free_slot()`, `xprt_rdma_allocate()`, `xprt_rdma_free()`.
  - I/O hook: `xprt_rdma_send_request()` marshals the request and kicks `frwr_send()`.
  - `xprt_rdma_print_stats()` exports transport and RDMA-specific counters.
  - Registration: `xprt_rdma_init()` / `xprt_rdma_cleanup()`.
- Dependencies:
  - Delegates actual connection and verbs resource work to `verbs.c`.
  - Uses generic SUNRPC xprt APIs for congestion, backlog, reconnect, rpcbind, timers, and optional backchannel hooks.
  - Sysctl tunables are only built under `CONFIG_SUNRPC_DEBUG`.
- Integration role:
  - This is the top client-facing transport glue that the generic RPC scheduler calls.
  - It converts scheduler/request lifecycle into xprtrdma-specific request buffers, marshaling, send posting, and reconnect behavior.
- Risks / constraints:
  - `xprt_rdma_send_request()` treats several failures as connection-fatal to preserve credit accounting.
  - `xprt_rdma_alloc_slot()` contains a subtle backlog recheck to close a race between buffer return and sleeping.
  - `xprt_rdma_free()` assumes MR cleanup may still be needed if a request terminates abnormally.
- Study notes:
  - The key control flow is `xprt_setup_rdma()` -> `xprt_rdma_connect()` -> `xprt_rdma_send_request()`.
  - For wire-format details, this file defers almost entirely to `rpc_rdma.c` and `verbs.c`.
