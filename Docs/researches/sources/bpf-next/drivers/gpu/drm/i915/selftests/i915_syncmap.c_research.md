# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_syncmap.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_syncmap.c`
Purpose: exhaustive mock tests for `i915_syncmap`, the compressed radix-like context→seqno tracking structure.

Important symbols/configuration: pretty-printer `i915_syncmap_print_to_buf()` dumps tree shape; tests validate init/free, single insert, joins above/below, neighbor packing into one leaf, compaction properties, and randomized insert/lookup/update behavior; helpers inspect leaf seqnos and bitmap/population invariants.

Dependencies/integration: uses internal syncmap helpers/macros such as `__sync_child`, `__sync_seqno`, `KSYNCMAP`, `SHIFT`, and random utilities.

Risks: relies on internal structure layout, so changes to compression/branching rules will require synchronized test updates; random test compares `seqno_later` expectations and can catch wraparound mistakes.

Study notes: this is effectively specification-by-test for syncmap topology and seqno ordering semantics.
