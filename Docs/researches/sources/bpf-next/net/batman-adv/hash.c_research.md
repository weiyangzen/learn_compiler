# Research: sources/bpf-next/net/batman-adv/hash.c

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/hash.c`
- Purpose: allocates, initializes, destroys, and lock-class-tags the generic per-bucket hlist hashtable used throughout batman-adv.
- Important symbols: `batadv_hash_new`, `batadv_hash_destroy`, `batadv_hash_set_lock_class`, and private `batadv_hash_init`.
- Dependencies/integration: paired with the inline add/remove operations in `hash.h`; BLA and DAT use separate hash instances with custom compare/hash callbacks.
- Risks/study notes: this file manages only container memory, not element reclamation; callers must purge entries first.
