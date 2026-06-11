# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_syncmap.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_syncmap.c`
- Purpose: custom radix-like cache mapping fence context IDs to latest synchronized seqno, used to suppress redundant synchronization.
- Important symbols/config: `struct i915_syncmap` (private), `i915_syncmap_init()`, `i915_syncmap_is_later()`, `i915_syncmap_set()`, `i915_syncmap_free()`, branching constants `KSYNCMAP`, `SHIFT`, `MASK`.
- Dependencies/integration: used by timeline/request dependency code to remember per-foreign-context sync points more compactly than generic trees while exploiting locality.
- Risks: this is a custom mutable tree with parent pointers and flexible arrays; prefix/height calculations must stay exact. Seqno comparison uses signed wraparound semantics (`seqno_later()`), so callers must feed monotonically comparable values.
- Study notes: the header comment and example are the key to understanding the structure; cached root movement toward the most recently used leaf is an optimization worth remembering.
