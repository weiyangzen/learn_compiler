# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_actions.c

Source group: `group-002577-d4f7360f42f9`
Grouped report: `Docs/researches/groups/group-002577-d4f7360f42f9_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_actions.c`
- Purpose: builds and manages flexible ACL action chains (“AFA” blocks), including encoding action records, splitting them into hardware-sized sets, deduplicating shared sets, and holding auxiliary resources like counters, mirrors, policers, samplers, and cookies.
- Important symbols: `struct mlxsw_afa` owns hash tables and global resource caches; `struct mlxsw_afa_block` is one rule’s action chain; `struct mlxsw_afa_set` is one encoded hardware set; `mlxsw_afa_block_commit()` finalizes the chain and links sets by KVDL pointer.
- Resource/caching model: sets are deduplicated by full encoded bytes plus `is_first`; forwarding entries are cached per `local_port`; cookies are cached in an rhashtable and indexed through an `idr`; policers are cached by `fa_index`; block-owned resources are tracked through `struct mlxsw_afa_resource` destructors.
- Encoded actions visible here: VLAN modify, trap/drop/trap-with-cookie, mirror, QoS DSCP/ECN/priority, forwarding, counter, policer, FID set, ignore, multicast router, IP rewrite, L4 port rewrite, and sampler.
- Hardware constraints handled here: `mlxsw_afa_block_need_split()` forces trap and police actions into different sets; set tails are either “goto next binding” or “next set pointer”; `dummy_first_set` is supported through `mlxsw_afa_ops`.
- Dependencies visible here: `item.h` bitfield helpers, trap IDs from `trap.h`, flow offload cookies, `rhashtable`, `idr`, `refcount_t`, and caller-provided hardware ops in `struct mlxsw_afa_ops`.
- Integration role: higher ACL code can describe policy actions declaratively via append helpers, while this file handles hardware packing, KVDL sharing, and cleanup semantics.
- Risks: lifetime management is dense and heavily refcounted; `mlxsw_afa_cookie_hash()` hashes `cookie_len / sizeof(u32)` words, so callers need cookie data shaped for that interface; policer sharing is keyed only by `fa_index`, so the caller must make that key uniquely represent the intended policer parameters.
- Study notes: read the lifecycle in order: `mlxsw_afa_create()` -> `mlxsw_afa_block_create()` -> append helpers -> `mlxsw_afa_block_commit()` -> `mlxsw_afa_block_destroy()`.
