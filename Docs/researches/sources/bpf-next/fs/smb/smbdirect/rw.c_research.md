# Research: sources/bpf-next/fs/smb/smbdirect/rw.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/rw.c`
- Purpose: executes RDMA read/write operations against peer-provided SMB Direct buffer descriptors.
- Important symbols/configuration: `smbdirect_connection_rdma_xmit()`, `smbdirect_connection_calc_rw_credits()`, `smbdirect_connection_rdma_get_sg_list()`, completion handlers for read/write CQEs. Credit consumption uses `sc->rw_io.credits`.
- Dependencies: `rdma_rw_ctx` helpers, scatterlist construction, descriptor format `smbdirect_buffer_descriptor_v1` from external headers, socket credit wait helper.
- Integration role: data-plane helper for upper SMB commands that choose direct RDMA transfer instead of ordinary `smbdirect_data_transfer` payload sends.
- Risks: `buf_len` is destructively adjusted while iterating descriptors and later logged, so traces may show truncated residual length rather than original length; partial descriptor trimming mutates caller-visible descriptor lengths; failure cleanup must unwind chained `rdma_rw_ctx` allocations and credits.
- Study notes: this path is server/client neutral at the transport level; direction is controlled by `is_read`, which maps to DMA direction and remote READ vs WRITE semantics.
