# Research: sources/bpf-next/security/tomoyo/memory.c

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/memory.c`
- Purpose: centralizes policy memory accounting/quota enforcement, shared name interning, group allocation, and initial namespace/domain bootstrap.
- Important symbols/config: quotas/counters (`tomoyo_memory_used`, `tomoyo_memory_quota`), alloc helpers (`tomoyo_memory_ok()`, `tomoyo_commit_ok()`), name store (`tomoyo_name_list`, `tomoyo_get_name()`), group allocator (`tomoyo_get_group()`), and boot initializer `tomoyo_mm_init()`.
- Dependencies: `tomoyo_policy_lock`, namespace/domain globals, hash helpers, and `tomoyo_fill_path_info()` for canonical string metadata.
- Integration role: almost every persistent TOMOYO object is created through these helpers; name interning is especially foundational because many equality checks rely on pointer identity after interning.
- Risks: memory quotas are enforced only for tracked categories and depend on `ksize()`; `tomoyo_warn_oom()` can panic during initialization if policy is not yet loaded; pointer-identity-based dedup requires all long-lived strings to come through `tomoyo_get_name()`.
- Study notes: understand this file before reasoning about duplicate detection in other files; many “same_*” checks compare interned pointers, not strings.
