# Research: sources/bpf-next/include/rdma/rdma_cm_ib.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/rdma_cm_ib.h`
- Purpose: small InfiniBand-specific extension to generic RDMA CM.
- Important symbols: `rdma_set_ib_path` and the constant `RDMA_UDP_QKEY`.
- Dependencies: `rdma/rdma_cm.h`.
- Integration role: gives IB users a manual path-record override path instead of `rdma_resolve_route`, and exposes the well-known global QKey for UDP/multicast use.
- Risks: manually supplying path records bypasses normal route resolution, so correctness shifts to the caller.
- Study notes: this file is intentionally narrow; it marks where generic CM stops and IB-specific routing knowledge begins.
