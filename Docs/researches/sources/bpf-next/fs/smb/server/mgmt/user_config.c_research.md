# Research: sources/bpf-next/fs/smb/server/mgmt/user_config.c

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/mgmt/user_config.c`
- Purpose: user login/logout object construction around userspace IPC responses.
- Important symbols: `ksmbd_login_user()`, `ksmbd_alloc_user()`, `ksmbd_free_user()`, `ksmbd_anonymous_user()`, `ksmbd_compare_user()`.
- Dependencies: IPC login/logout requests, optional extension response for supplementary groups, memory allocation helpers.
- Integration role: converts netlink login responses into in-kernel `ksmbd_user` objects used by sessions and tree connects.
- Risks: `ksmbd_alloc_user()` trusts `resp->hash_sz` for allocation/copy sizing; correctness depends on ABI discipline. `ksmbd_compare_user()` compares passkey bytes using `u1->passkey_sz` without separately checking `u2->passkey_sz`, so equality assumes matching stored lengths for identical users.
- Study notes: user objects own the password-derived key material (`passkey`) used later for NTLMv2 auth, so cleanup uses plain `kfree`, not explicit sensitive wipe in this file.
