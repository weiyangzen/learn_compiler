# Research: sources/bpf-next/fs/netfs/read_collect.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/read_collect.c`
Purpose: read-side result collection and completion assessment for buffered, direct, and single-object reads. Important symbols: `netfs_collect_read_results()`, `netfs_read_collection()`, `netfs_read_subreq_progress()`, `netfs_read_subreq_terminated()`, `netfs_cache_read_terminated()`, and folio unlock helpers. Dependencies/integration: consumes subrequests produced elsewhere, updates request progress, unlocks/marks folios, triggers retries, invokes `ki_complete`, and optionally starts copy-to-cache. Risks: front-of-queue collection logic is stateful and intertwined with folio unlock timing, EOF/short-read semantics, and pause/retry signaling.
