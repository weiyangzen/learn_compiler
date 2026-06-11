# Research: sources/bpf-next/net/batman-adv/hash.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/hash.h`
- Purpose: generic inline hashtable operations and callback typedefs.
- Important symbols: callback types `batadv_hashdata_compare_cb` / `batadv_hashdata_choose_cb`, `struct batadv_hashtable`, inline `batadv_hash_add()`, and inline `batadv_hash_remove()`.
- Dependencies/integration: the design is RCU-friendly but caller-managed; compare and choose callbacks define the table’s logical key and must remain consistent.
- Risks/study notes: per-bucket spinlocks serialize mutation, but readers are external; `batadv_hash_remove()` returns the removed `hlist_node *` as `void *`, so callers must cast correctly and handle the dropped hash reference themselves.
