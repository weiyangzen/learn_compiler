# Research: sources/bpf-next/kernel/user.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/user.c`
- Purpose: core “user cache” implementation providing `init_user_ns`, `root_user`, and hashed `struct user_struct` allocation/refcounting by global kuid.
- Important symbols: `init_user_ns` statically seeds the initial user namespace mappings; `alloc_uid()`, `find_user()`, `free_uid()` manage `user_struct`; `uidhash_table` stores cached users.
- Dependencies/config: uses slab cache `uid_cachep`, spinlock-protected hash chains, optional epoll per-user counters, and exports `init_binfmt_misc` when enabled.
- Integration role: supplies persistent per-user kernel accounting objects and the root namespace baseline used broadly across the kernel.
- Risks: hash/refcount paths mix IRQ-safe locking with RCU-freed task contexts; `free_uid()` must not accidentally run softirqs in the wrong state, hence the careful locking comment.
- Study notes: separate `user_struct` accounting from `user_namespace`; this file handles the former, while namespace hierarchy/limits live elsewhere.
