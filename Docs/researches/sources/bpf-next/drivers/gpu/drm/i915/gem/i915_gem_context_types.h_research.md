# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_context_types.h

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_context_types.h`
Purpose: type definitions and extensive lifecycle documentation for GEM contexts, engine sets, and proto-contexts. Important symbols are `struct i915_gem_engines`, `struct i915_gem_proto_engine`, `struct i915_gem_proto_context`, and `struct i915_gem_context`, including flag bit layouts and comments explaining the proto-context design. Integration role is the data-model contract used by the implementation and headers; study note is that the long comment on proto-contexts is critical for understanding why some parameters are mutable only before real context instantiation.
