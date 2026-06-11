# Research: sources/bpf-next/include/linux/nfslocalio.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfslocalio.h`
- Purpose: client/server local-I/O acceleration interface for NFS when server is local.
- Key symbols: `nfs_uuid_t`, UUID probe/lifecycle APIs, client enable/disable/invalidate APIs, `nfsd_localio_operations`, `nfs_open_local_fh()`, inline put helpers.
- Dependencies/integration: compiled only with `CONFIG_NFS_LOCALIO`; bridges NFS client, nfsd, auth domains, net namespaces, and local file handles.
- Risks/study notes: RCU and module lifetime are explicitly relevant; helpers document shutdown races around `nfsd_net_put()` and local file teardown.
