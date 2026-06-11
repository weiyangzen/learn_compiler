# Research: sources/bpf-next/security/apparmor/path.c

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/path.c`
- Purpose: pathname rendering for mediation, including namespace/chroot-relative handling, disconnected-path policy, deleted-entry handling, and directory slash normalization.
- Important symbols: `prepend`, `disconnect`, `d_namespace_path`, `aa_path_name`.
- Dependencies: VFS path helpers (`__d_path`, `d_absolute_path`, `dentry_path_raw`), global `aa_g_path_max`, mount namespace tests (`our_mnt`), and path flags from policy/profile configuration.
- Integration role: shared utility for file and mount mediation. Many authorization paths rely on its canonicalized string plus `info` error text for audit.
- Risks: subtle semantics around disconnected mounts, internal mounts, chroot-relative output, and deleted dentries; callers may receive partial names on failure, suitable for audit only, not mediation.
- Study notes: the major branch is “connected absolute path” versus “disconnected/internal path”. `aa_path_name` explicitly documents the audit-only nature of names returned on error.
