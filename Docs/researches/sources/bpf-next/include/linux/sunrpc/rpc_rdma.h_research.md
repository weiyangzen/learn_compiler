# Research: sources/bpf-next/include/linux/sunrpc/rpc_rdma.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/rpc_rdma.h`
Purpose: RPC-over-RDMA v1 wire-format definitions and encode/decode helpers. Important symbols/config: version/proc/error enums, XDR size constants, `struct rpcrdma_connect_private`, buffer-size encode/decode helpers, and inline XDR segment encoders/decoders for RDMA and Read segments. Dependencies/integration: depends on endian/types helpers plus `xdr_encode_hyper()`/`xdr_decode_hyper()`. Risks/study notes: packed wire layouts and numeric enums are ABI-sensitive; the connection-private format is explicitly append-only; inline size encoding assumes KiB units.
