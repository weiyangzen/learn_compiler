# Research: sources/bpf-next/drivers/md/dm-cache-policy.c

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-cache-policy.c`
- Purpose: policy type registry, module loading, module refcount acquisition/release, and generic create/destroy/name/version/hint-size wrappers.
- Important symbols/configuration: `register_lock`, `register_list`, `dm_cache_policy_register()`, `dm_cache_policy_unregister()`, `dm_cache_policy_create()`, `dm_cache_policy_destroy()`, `dm_cache_policy_get_name()`, `dm_cache_policy_get_version()`, `dm_cache_policy_get_hint_size()`.
- Dependencies: `dm-cache-policy-internal.h`, `dm.h`, kernel module loader/refcount APIs, slab.
- Integration role: decouples the core cache target from specific policy implementations. Policies are discovered by name, `request_module("dm-cache-%s", name)` is used on demand, and successful instances retain the defining module until destroyed.
- Risks: registration rejects hint sizes other than 0 or 4, so policy ABI is intentionally narrow. `get_policy()` treats refcount acquisition failure like “not usable” and falls back to `request_module()`, which may obscure the root cause in logs.
- Study notes: alias policies are represented via `dm_cache_policy_type.real`; `dm_cache_policy_get_name()` reports the real policy name when an alias was used.
