# Research: sources/bpf-next/kernel/livepatch/shadow.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/livepatch/shadow.c`
- Purpose/integration: generic “shadow variable” facility for attaching livepatch-managed side data to arbitrary `<obj,id>` pairs.
- Key symbols/deps: global RCU hashtable `klp_shadow_hash`, spinlock `klp_shadow_lock`, allocator path `__klp_shadow_get_or_alloc()`, and cleanup APIs `klp_shadow_free()` / `klp_shadow_free_all()`. Constructor/destructor callbacks run under lock for uniqueness.
- Risks/study notes: API guarantees uniqueness but not data-level synchronization; callers must protect shadow payload semantics themselves. Constructors run in atomic context, so they cannot sleep. `free_all` deletes while iterating the hash, worth checking for macro safety in the current kernel hashtable implementation.
