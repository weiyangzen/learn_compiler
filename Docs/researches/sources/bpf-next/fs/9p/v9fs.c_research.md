# Research: sources/bpf-next/fs/9p/v9fs.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/v9fs.c`
- Purpose: top-level 9P module/session logic: mount-option parsing, session creation/teardown, sysfs exposure, inode cache management, and filesystem registration.
- Dependencies/integration: sits above the 9P client/transport layer and below `vfs_super.c`; `v9fs_param_spec` defines the fs_context ABI, and `v9fs_session_init()` finalizes protocol/access/cache semantics. Risks/study notes: runtime policy is heavily derived from protocol/version/access combinations; `Opt_privport` assigns `rdma_opts->port = true`, which looks suspicious versus the neighboring `privport` handling.
