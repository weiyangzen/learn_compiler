# Research: sources/bpf-next/net/sunrpc/xprtrdma/frwr_ops.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/frwr_ops.c`
Purpose: Fast Registration Work Request (FRWR) memory-registration backend for RPC/RDMA, covering MR lifecycle, device capability sizing, map/send/unmap flows, and special write-pad MR setup.

Important symbols/configuration:
- MR lifecycle: `frwr_mr_init`, `frwr_mr_release`, `frwr_reset`, `frwr_mr_put`, `frwr_mr_unmap`.
- Capability setup: `frwr_query_device` computes FR depth, max requests, WR counts, MR type (`IB_MR_TYPE_MEM_REG` vs `IB_MR_TYPE_SG_GAPS`).
- Mapping: `frwr_map` turns XDR head/pages/tail into SGEs and prepares `IB_WR_REG_MR`.
- Sending: `frwr_send` chains FRWR register WRs ahead of the SEND WR.
- Invalidation: `frwr_unmap_sync`, `frwr_unmap_async`, completion handlers `frwr_wc_*`, remote invalidation handling `frwr_reminv`.
- Special case: `frwr_wp_create` registers a write-padding MR.

Dependencies/integration role:
- Tied closely to `rpcrdma_req`, `rpcrdma_ep`, and InfiniBand verbs (`ib_alloc_mr`, `ib_map_mr_sg`, `ib_post_send`, `ib_dereg_mr`).
- Supplies the low-level zero-copy data movement and fencing guarantees required by RPC/RDMA send/reply paths.

Risks:
- Ordering assumptions are critical: register WRs must precede SEND, invalidate WRs must fully fence remote access before buffer reuse.
- Error recovery intentionally forces disconnect because flushed/in-flight MRs are not trusted after transport failure.
- `frwr_map` behavior changes materially depending on SG-gap support; large payloads may be split across multiple MRs.

Study notes:
- Best read as three flows:
- setup (`frwr_query_device`, `frwr_mr_init`),
- outbound map/send (`frwr_map`, `frwr_send`),
- completion/unmap (`frwr_unmap_*`, `frwr_wc_*`).
- Comments are unusually valuable here; they explain transport recovery assumptions.
