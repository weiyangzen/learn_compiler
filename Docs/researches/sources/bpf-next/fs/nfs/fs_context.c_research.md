# Research: sources/bpf-next/fs/nfs/fs_context.c

Source group: `group-003610-e19837409175`
Grouped report: `Docs/researches/groups/group-003610-e19837409175_research.md`

## `sources/bpf-next/fs/nfs/fs_context.c`
- Purpose: NFS mount option parsing and validation for the new `fs_context` API, including text options, legacy monolithic mount data, NFSv4 compatibility data, transport/security validation, and filesystem type setup.
- Important symbols:
  `nfs_fs_parameters` defines the accepted mount options and parsing modes.
  `nfs_fs_context_parse_param` is the main option dispatcher mutating `struct nfs_fs_context`.
  `nfs23_parse_monolithic` and `nfs4_parse_monolithic` translate old binary mount payloads into the new context.
  `nfs_fs_context_validate` performs cross-field consistency checks, parses `source` into `host:path`, loads the correct NFS version module, and fixes `fc->fs_type`.
  `nfs_init_fs_context` seeds defaults or copies remount state.
- Dependencies/configuration:
  uses generic fs_parser APIs, RPC transport lookup, security key lookup for TLS transport security, and NFS version modules discovered via `find_nfs_version`.
  defaults depend on build config: `CONFIG_NFS_V3`, `CONFIG_NFS_V4`, `CONFIG_KEYS`, and optional UDP disablement.
- Integration role: this is the mount-time front door for the NFS client; everything later in superblock creation assumes `nfs_fs_context` has been normalized here.
- Risks:
  many options have coupled semantics, e.g. `minorversion` only valid with `vers=4`, `xprtsec` only with TCP, `migration` only with v4.0.
  source parsing intentionally rejects host lists and requires strict `host:path` formatting.
  legacy binary parsing carries compatibility quirks like SELinux `context` reinflation and older `nfs_mount_data` version fallthrough logic.
- Study notes: when tracing mount behavior, read in this order:
  parameter table,
  `nfs_fs_context_parse_param`,
  `nfs_fs_context_validate`,
  `nfs_get_tree`.
