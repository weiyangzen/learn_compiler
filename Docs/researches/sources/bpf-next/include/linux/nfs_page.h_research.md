# Research: sources/bpf-next/include/linux/nfs_page.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs_page.h`
- Purpose: NFS page/folio request wrapper and pageio aggregation framework.
- Key symbols: `nfs_page`, page flag enum, `nfs_pageio_ops`, `nfs_rw_ops`, `nfs_pgio_mirror`, `nfs_pageio_descriptor`, creation/add/complete APIs, inline request/list helpers.
- Dependencies/integration: sits between VFS pagecache/folio handling and NFS RPC read/write/commit engines, including pNFS mirror support.
- Risks/study notes: page-group locking and request list manipulation are central; `PG_FOLIO` gates whether `wb_page` or `wb_folio` is valid.
