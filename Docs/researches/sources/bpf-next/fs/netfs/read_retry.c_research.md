# Research: sources/bpf-next/fs/netfs/read_retry.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/read_retry.c`
Purpose: reissue logic for failed or partial read subrequests, including promotion of cache-read failures to server downloads and possible request reshaping. Important symbols: `netfs_retry_reads()`, `netfs_retry_read_subrequests()`, `netfs_reissue_read()`, and `netfs_unlock_abandoned_read_pages()`. Dependencies/integration: uses filesystem hooks `retry_request`, `prepare_read`, `issue_read`, and request iterators/limits to rebuild the subrequest sequence after quiescing the stream. Risks: list surgery is intricate, especially when coalescing/splitting retry spans and preserving iterator coverage and boundary flags.
