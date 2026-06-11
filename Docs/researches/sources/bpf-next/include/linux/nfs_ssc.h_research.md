# Research: sources/bpf-next/include/linux/nfs_ssc.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs_ssc.h`
- Purpose: server-side copy (SSC) cross-module registration hooks between NFS client and nfsd.
- Key symbols: `nfs4_ssc_client_ops`, `nfs_ssc_client_ops`, `nfs_ssc_client_ops_tbl`, register/unregister APIs, `nfs42_ssc_open/close()`, `nfsd4_ssc_umount_item`.
- Dependencies/integration: bridges NFSv4.2 inter-server copy support and superblock deactivation callbacks.
- Risks/study notes: header lacks a normal include guard in the snippet, so multiple inclusion relies on included headers or build discipline; inline helpers return `ERR_PTR(-EIO)` when ops are absent.
