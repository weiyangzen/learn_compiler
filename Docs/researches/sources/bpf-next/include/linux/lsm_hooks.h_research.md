# Research: sources/bpf-next/include/linux/lsm_hooks.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lsm_hooks.h`
- Purpose: core LSM framework types/macros for hook registration, static-call plumbing, and LSM metadata.
- Important symbols: `union security_list_options`, `struct lsm_static_call`, `lsm_static_calls_table`, `lsm_id`, `security_hook_list`, `lsm_blob_sizes`, `LSM_HOOK_INIT`, `security_add_hooks()`, `struct lsm_info`, `DEFINE_LSM`, `DEFINE_EARLY_LSM`, `lsm_get_xattr_slot()`.
- Dependencies/integration: builds directly on `lsm_hook_defs.h`, static calls, jump labels, RCU lists, xattrs, and compile-time `MAX_LSM_COUNT`.
- Risks/study notes: the framework stores callbacks in reverse-filled static-call arrays to minimize dispatch overhead; blob size accounting is part of multi-LSM object layout, so additions affect shared security blob packing.
