# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_list_util.h

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_list_util.h`
Purpose: local list helpers not provided by generic list APIs. Key symbols: `__list_del_many()` for relinking a list head to a new first element, and `list_is_last_rcu()` using `READ_ONCE()`. Dependencies/integration: built on `<linux/list.h>` plus rwonce primitives for lockless/RCU-sensitive access. Risks/study notes: these helpers assume callers already preserve list invariants; `__list_del_many()` is low-level and easy to misuse if `first`/`head` are not from the same list state.
