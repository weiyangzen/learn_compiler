# Research: sources/bpf-next/include/linux/nfs_iostat.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs_iostat.h`
- Purpose: user-visible enum definitions for per-mount NFS statistics.
- Key symbols: `NFS_IOSTAT_VERS`, byte counter enum, event counter enum.
- Dependencies/integration: consumed by client stats export paths and monitoring tools.
- Risks/study notes: comments define exact semantics; enum order is effectively ABI for exported stats arrays.
