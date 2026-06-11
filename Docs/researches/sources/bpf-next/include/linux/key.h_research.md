# Research: sources/bpf-next/include/linux/key.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/key.h`
- Purpose: primary in-kernel API/ABI-facing header for the key/keyring subsystem. It defines permission bits, lookup semantics, the core `struct key`, key payload/reference encoding, and the public allocation/search/update/request interfaces.
- Important symbols/config: `CONFIG_KEYS` gates the real API; otherwise most operations collapse to no-op/NULL stubs. Permission masks are split by possessor/user/group/other (`KEY_POS_*`, `KEY_USR_*`, etc.). `key_ref_t` is a tagged pointer using bit 0 to encode possession; helpers `make_key_ref()`, `key_ref_to_ptr()`, `is_key_possessed()` are mandatory for safe use.
- Data layout/integration: `struct key` mixes lifecycle (`usage`, `state`, `flags`), identity (`serial`, `type`, `description`, `domain_tag`), security/ownership (`uid`, `gid`, `perm`, `security`), and either payload or keyring membership structures. The union comment around `struct keyring_index_key` is ABI-sensitive inside the struct layout. Search/request flows are exposed via `request_key*()`, `keyring_search()`, `lookup_user_key()`, `key_lookup()`.
- Dependencies/risks/study notes: depends on RCU, refcounting, semaphores, assoc arrays, uid/gid, creds, and optional net namespaces (`request_key_net`). Concurrency is explicit: payload dereference must use `dereference_key_*`/`rcu_assign_keypointer()`, and `key_read_state()` uses acquire semantics. Study the `flags`, `restrict_link`, and `KEY_ALLOC_*` behaviors carefully; misuse of raw `key_ref_t` or state/payload reads would be easy to get wrong.
