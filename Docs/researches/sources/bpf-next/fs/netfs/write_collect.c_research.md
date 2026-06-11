# Research: sources/bpf-next/fs/netfs/write_collect.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/write_collect.c`
Purpose: write-side result collection, assessment, folio writeback completion, and retry triggering across potentially multiple streams (server upload and cache write). Important symbols: `netfs_folio_written_back()`, `netfs_collect_write_results()`, `netfs_write_collection()`, `netfs_write_collection_worker()`, and `netfs_write_subrequest_terminated()`. Dependencies/integration: consumes subrequest completions from upload/cache backends, clears folio private/group state, updates mapping errors, and completes async `kiocb`s. Risks: correctness depends on computing the minimum collected point across streams, handling partial writes/retries, and not releasing folios/groups too early.
