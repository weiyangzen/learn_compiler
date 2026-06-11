# Research: sources/bpf-next/fs/smb/server/mgmt/share_config.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/mgmt/share_config.h`
- Purpose: share configuration object definition plus mode/flag helper APIs.
- Important symbols: `struct ksmbd_share_config`, invalid UID/GID sentinels, `share_config_create_mode()`, `share_config_directory_mode()`, `test_share_config_flag()`, refcounted put/get declarations.
- Dependencies: hashtable/path/unicode kernel types.
- Integration role: common share metadata consumed by tree connects and VFS operations.
- Risks: `share_config_create_mode()` and `_directory_mode()` treat `posix_mode == 0` as “unset” via `?:`, which is intentional but means a literal mode `0` does not stay `0` through masking.
- Study notes: `veto_list` is opaque here; matching behavior lives in `share_config.c`.
