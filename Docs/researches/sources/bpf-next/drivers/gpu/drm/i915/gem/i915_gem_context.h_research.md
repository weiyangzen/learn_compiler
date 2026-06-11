# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_context.h

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_context.h`
Purpose: inline accessors and public declarations for GEM context management. Important symbols are the flag helpers (`is_closed`, `is_bannable`, `is_persistent`, `user_engines`, `uses_protected_content`), ref helpers, engine-lock helpers, lookup APIs, and iterator helpers. Integration role is to expose the context subsystem to the rest of i915 with lightweight invariants; study note is that many semantics are encoded as tiny flag helpers here while the heavy behavior lives in `i915_gem_context.c`.
