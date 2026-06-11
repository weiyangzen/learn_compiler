# Research: sources/bpf-next/fs/smb/server/mgmt/user_config.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/mgmt/user_config.h`
- Purpose: user object definition and tiny accessor/flag helpers.
- Important symbols: `struct ksmbd_user`, `user_guest()`, `set_user_flag()`, `test_user_flag()`, `user_passkey()`, `user_name()`, `user_uid()`, `user_gid()`.
- Dependencies: includes server `glob.h`, which indirectly exposes debug/memory macros and user flag definitions through other includes.
- Integration role: common user/session identity representation for auth, VFS credential override, and tree connection policy.
- Risks: `set_user_guest()` is an empty stub, suggesting either obsolete API surface or a placeholder; callers expecting it to mutate state would be wrong.
- Study notes: supplementary groups are stored in `sgid`/`ngroups` only when the extension response is present.
