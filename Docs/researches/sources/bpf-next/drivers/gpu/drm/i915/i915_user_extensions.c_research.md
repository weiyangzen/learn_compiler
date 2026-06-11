# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_user_extensions.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_user_extensions.c`
- Purpose: generic parser/dispatcher for chained userspace extension structs in i915 uAPI.
- Important symbols/config: `i915_user_extensions()`, stack-depth cap `512`, MBZ validation via `check_user_mbz()`, speculative-execution hardening via `array_index_nospec()`.
- Dependencies/integration: used by uAPI ioctl parsing code to walk `struct i915_user_extension` linked lists and dispatch per-extension handlers from a function table.
- Risks: untrusted userspace pointers drive the traversal; the function defends against deep chains, reserved-field misuse, bad indexes, and bad next pointers, but handler-specific validation still lives elsewhere.
- Study notes: this is a reusable pattern for i915 extensible ioctls; “name” is table index, not string.
