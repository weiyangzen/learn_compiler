# Research: sources/bpf-next/include/linux/sunrpc/svc_rdma_pcl.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/svc_rdma_pcl.h`
Purpose: parsed chunk list abstraction for RPC/RDMA server request/reply chunk handling. Important symbols/config: `struct svc_rdma_segment`, `svc_rdma_chunk`, `svc_rdma_pcl`, list/segment iteration macros, `pcl_chunk_end_offset()`, and allocation/process APIs for call/read/write chunks. Dependencies/integration: used by `svc_rdma.h` send/receive contexts to describe chunked payload placement. Risks/study notes: iteration macros assume well-formed lists and positive segment counts; payload/end-offset math must stay aligned with XDR padding rules.
