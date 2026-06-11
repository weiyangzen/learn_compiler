# Research: sources/bpf-next/include/linux/netfs.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfs.h`
- Purpose: generic network-filesystem helper library API for buffered/unbuffered I/O, cache integration, and request orchestration.
- Key symbols: `netfs_inode`, `netfs_group`, `netfs_folio`, `netfs_io_stream`, `netfs_cache_resources`, `netfs_io_subrequest`, `netfs_io_request`, `netfs_request_ops`, `netfs_cache_ops`, high-level read/write/address-space APIs.
- Dependencies/integration: plugs filesystem-specific ops into common request splitting/collection and optional fscache; exposes inline inode helpers and lifecycle APIs.
- Risks/study notes: many flags encode state machines on requests/subrequests; this is concurrency-heavy with workqueues, refcounts, waitqueues, and folio-private tagging; deprecated paths (`PG_private_2`, `folio_start_private_2`) still exist.
