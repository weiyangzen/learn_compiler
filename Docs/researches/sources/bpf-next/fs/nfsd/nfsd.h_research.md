# Research: sources/bpf-next/fs/nfsd/nfsd.h

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/nfsd.h`
- Purpose: central public header for the `fs/nfsd` subtree; declares server-wide constants, exported entrypoints, version/state helpers, debug hooks, and a large block of pre-encoded NFS/NFSv4 error/status definitions.
- Important symbols: version bounds `NFSD_MINVERS..NFSD_MAXVERS`, `NFSD_SUPPORTED_MINOR_VERSION`, `NFSD_MAX_OPS_PER_COMPOUND`, `struct nfsd_genl_rqstp`, `struct nfsdfs_client`, and service control APIs such as `nfsd_svc`, `nfsd_set_nrthreads`, `nfsd_create_serv`, `nfsd_destroy_serv`.
- Version/config handling: `nfsd_support_version`, `nfsd_vers`, `nfsd_minorversion`, `nfsd_reset_versions` are the control surface used by `nfsctl.c` and `nfssvc.c`. Many functions have `#ifdef CONFIG_NFSD_V4` or similar stubs to keep non-v4 builds linkable.
- NFSv4 protocol metadata: defines supported attribute bitmasks (`NFSD4_*_SUPPORTED_ATTRS_WORD*`, writable masks, exclusive-create masks), helpers like `nfsd4_set_netaddr`, `bmval_is_subset`, and `nfsd_attrs_supported`.
- Error model: the long `nfserr_*` macro block canonicalizes host-side code to on-wire big-endian protocol status values, including internal-only enumerated values like `NFSERR_EOF`, `NFSERR_REPLAY_ME`, and `NFSERR_SYMLINK_NOT_DIR`.
- Dependencies: pulls in kernel NFS protocol headers, sunrpc service transport headers, `export.h`, `netns.h`, and `stats.h`; this header is a hub between dispatch, filehandle, state, and admin code.
- Risks: because it mixes declarations, inline helpers, and protocol constants, changes here ripple widely across ABI-visible behavior; attribute masks and error mappings are especially protocol-sensitive.
- Study notes: use this as the index for the subsystem. If a symbol in these files is not locally defined, it is often declared here with the relevant config contract visible.
