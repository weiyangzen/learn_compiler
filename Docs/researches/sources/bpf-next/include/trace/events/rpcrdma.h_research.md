# Research: sources/bpf-next/include/trace/events/rpcrdma.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/rpcrdma.h`
Purpose: comprehensive trace header for RPC-over-RDMA client and server transports, covering connection management, request marshalling, chunk encoding/decoding, MR/DMA handling, CQ completions, callbacks, and many failure paths. Important symbols/configuration: heavy use of `DECLARE_EVENT_CLASS`/macro instantiation keeps CQ/completion, chunk, MR, and address-bearing payloads consistent; enums for DMA direction, chunk type, and server RDMA procedures are exported for symbolic printing; helpers from `trace/misc/rdma.h` and `trace/misc/sunrpc.h` supply status/address formatting. Dependencies: `linux/scatterlist.h`, `linux/sunrpc/rpc_rdma_cid.h`, `linux/tracepoint.h`, `rdma/ib_cm.h`, and many externally defined RPC/RDMA structs. Integration role: this is the dominant observability contract for `rpcrdma`/`svcrdma` behavior and on-wire/offload state. Risks/study notes: the ABI surface is large and pointer-heavy, many nested-pointer assumptions appear in `TP_fast_assign`, and user tooling can easily become dependent on exact symbolic strings and field naming.
