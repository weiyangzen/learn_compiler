# Research: sources/bpf-next/fs/nfsd/export.h

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/export.h`
- Purpose: public header for nfsd export state, export cache objects, fs-locations metadata, per-export stats, and access-check APIs.
- Important symbols: `struct svc_export`, `struct svc_expkey`, `struct nfsd4_fs_locations`, `struct exp_flavor_info`, `struct export_stats`; helpers `exp_put()` and `exp_get()` wrap cache refcounting.
- Dependencies/configuration: pulls in sunrpc cache, percpu counters, workqueues, `uapi/linux/nfsd/export.h`, and `linux/nfs4.h`. `EX_UUID_LEN`, `MAX_FS_LOCATIONS`, and `MAX_SECINFO_LIST` shape ABI-visible parsing/formatting in `export.c`.
- Integration role: shared contract between export management, filehandle verification, request dispatch, and NFSv4 security flavor handling.
- Risks/study notes: `svc_export` mixes cache object state, transport security policy, layout/device mapping, and stats, so callers must respect `cd` ownership and deferred release rules. `svc_expkey.ek_fsid[6]` implies fixed maximum encoded fsid footprint; pair this with `key_len(fsidtype)` usage in `export.c`.
