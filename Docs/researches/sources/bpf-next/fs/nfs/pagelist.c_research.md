# Research: sources/bpf-next/fs/nfs/pagelist.c

Source group: `group-003615-57455bf23ef0`
Grouped report: `Docs/researches/groups/group-003615-57455bf23ef0_research.md`

## `sources/bpf-next/fs/nfs/pagelist.c`
- Purpose: core NFS page-request aggregation layer. It allocates `struct nfs_page`, manages request/page-group lifetimes, coalesces page/folio-backed I/O into `nfs_pgio_header` RPCs, supports mirroring, and drives resend/recoalesce/error paths.
- Important symbols/configuration: slab cache `nfs_page_cachep`; iterator helpers `nfs_page_iter_page_*`; request lifecycle `nfs_page_create*`, `nfs_free_request`, `nfs_release_request`; page-group locking/synchronization `nfs_page_set_headlock`, `nfs_page_group_lock`, `nfs_page_group_sync_on_bit`; pageio setup/execution `nfs_pageio_init`, `nfs_generic_pgio`, `nfs_pageio_add_request`, `nfs_pageio_complete`, `nfs_pageio_resend`; RPC glue `nfs_pgio_rpcsetup`, `nfs_initiate_pgio`; exported defaults `nfs_pgio_rw_ops`.
- Dependencies: NFS core headers plus local `internal.h`, `pnfs.h`, `nfstrace.h`, `fscache.h`; RPC layer via `struct rpc_call_ops`, `rpc_run_task`, wait queues; pNFS hooks through descriptor ops like `pg_get_mirror`, `pg_test`, `pg_doio`; tracing via `trace_nfs_pgio_error`.
- Integration role: this is the generic batching engine beneath read/writeback paths. Higher-level NFS and pNFS code populate `nfs_pageio_descriptor` ops, feed `nfs_page` requests in, and receive aggregated RPCs or fallback cleanup. `pnfs.c` reuses this machinery by swapping in pNFS-aware `pg_*` ops and resend logic.
- Risks: heavy concurrency around bitlocks, page-group teardown, and `io_count` wakeups; subtle partial-split logic in `__nfs_pageio_add_request` mutates the original request after subrequest success; mirror allocation failures silently degrade to one mirror; accounting bugs here would corrupt request lifetime or over/under-build the page array.
- Study notes: the file has three main layers: request objects, page-group synchronization, and descriptor-driven batching. Follow `nfs_pageio_add_request` -> `__nfs_pageio_add_request` -> `nfs_pageio_do_add_request` -> `nfs_pageio_doio` to understand the hot path.
