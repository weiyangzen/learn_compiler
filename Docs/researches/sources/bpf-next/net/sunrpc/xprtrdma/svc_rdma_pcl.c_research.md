# Research: sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_pcl.c

Source group: `group-004147-2e8f4d026aa8`
Grouped report: `Docs/researches/groups/group-004147-2e8f4d026aa8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_pcl.c`
- Purpose: parsed chunk list (PCL) support on the server: allocate, populate, order, and walk Read/Write/Reply chunk metadata extracted from incoming transport headers.
- Important symbols:
  - `pcl_free()` tears down parsed chunk lists.
  - `pcl_alloc_call()`, `pcl_alloc_read()`, `pcl_alloc_write()` convert raw XDR chunk encodings into `svc_rdma_chunk` objects and segment arrays.
  - `pcl_lookup_position()` / `pcl_insert_position()` maintain Read chunks sorted by `ch_position`.
  - `pcl_process_nonpayloads()` walks an `xdr_buf` while skipping already-RDMA-placed result payload regions, invoking an actor on the remaining inline regions.
- Dependencies:
  - Uses `xdr_decode_read_segment`, `xdr_decode_rdma_segment`, list helpers, and xdr subsegment extraction.
  - Consumers in send path use `pcl_process_nonpayloads()` to decide what still needs inline Send or Reply chunk Write coverage.
- Integration role:
  - Shared metadata layer between header decode (`svc_rdma_recvfrom.c`), RDMA Read construction (`svc_rdma_rw.c`), and reply/send encoding (`svc_rdma_sendto.c`).
- Risks / constraints:
  - `pcl_alloc_read()` explicitly lacks overlap checking for chunk ranges.
  - Allocation sizes depend on previously counted segment/chunk counts being trustworthy.
  - `pcl_process_nonpayloads()` assumes 4-byte XDR alignment in both `xdr->len` and `ch_position`.
- Study notes:
  - This file is the semantic model of chunk lists; understanding `ch_position`, `ch_length`, and `ch_payload_length` is important for the rest of server-side RDMA logic.
