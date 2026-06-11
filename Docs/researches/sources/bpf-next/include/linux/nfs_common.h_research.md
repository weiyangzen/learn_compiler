# Research: sources/bpf-next/include/linux/nfs_common.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs_common.h`
- Purpose: common client/server error translation API.
- Key symbols: `nfs_stat_to_errno()`, `nfs4_stat_to_errno()`, `nfs_localio_errno_to_nfs4_stat()`.
- Dependencies/integration: bridges protocol status codes to Linux errno space and back for localio.
- Risks/study notes: only declarations; semantics matter for user-visible error propagation.
