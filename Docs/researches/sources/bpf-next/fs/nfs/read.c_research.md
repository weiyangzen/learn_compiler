# Research: sources/bpf-next/fs/nfs/read.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs/read.c`
- Purpose: Read-side page-cache and readahead engine for the NFS client. It allocates `nfs_pgio_header`s, batches folios into `nfs_pageio_descriptor`s, submits READ RPCs, and completes or retries them.
- Important symbols/configuration: `nfs_pageio_init_read`, `nfs_pageio_complete_read`, `nfs_read_add_folio`, `nfs_do_read_folio`, and `nfs_readahead` are the main entry points; `nfs_async_read_completion_ops` wires cleanup/completion; `nfs_readpage_retry/result` handles short reads and pNFS fallback; `nfs_rdata_cachep` is the slab cache for read headers.
- Dependencies/integration: Uses generic NFS pgio/pageio infrastructure, netfs/fscache helpers, tracing, stats, and optional pNFS layout driver `pg_read_ops`. `NFS_PROTO(inode)->read_done` delegates protocol-specific post-RPC handling back to `proc.c`/v3/v4 backends.
- Risks/study notes: EOF and short-read handling is subtle: zero-filling is driven by `good_bytes` and `NFS_IOHDR_EOF`, not just RPC status. The file assumes one read mirror only; mirrored reads are warned against. Context error propagation uses `ctx->error` and folio lock state, so completion ordering matters.
