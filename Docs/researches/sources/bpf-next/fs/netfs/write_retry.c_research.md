# Research: sources/bpf-next/fs/netfs/write_retry.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/write_retry.c`
Purpose: quiesce active write streams and rebuild/reissue subrequests that need retry. Important symbols: `netfs_retry_writes()` and `netfs_retry_write_stream()`. Dependencies/integration: reuses stream `prepare_write`, request `retry_request`, iterator limiting, and subrequest allocation to renegotiate write sizing after failures or short writes. Risks: similar to read retry but more complex because there may be multiple active streams and future content-encryption TODOs are explicitly unimplemented.
