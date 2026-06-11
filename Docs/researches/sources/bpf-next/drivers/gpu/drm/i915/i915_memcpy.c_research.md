# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_memcpy.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_memcpy.c`
Purpose: accelerated memcpy-from-write-combined memory using SSE4.1 `movntdqa`. Key symbols: static key `has_movntdqa`, aligned path `__memcpy_ntdqa()`, unaligned path `__memcpy_ntdqu()`, public `i915_memcpy_from_wc()`, `i915_unaligned_memcpy_from_wc()`, and `i915_memcpy_init_early()`. Dependencies/integration: uses kernel FPU sections, static CPU feature checks, and intentionally disables the optimization under hypervisors lacking VEX emulation. Risks/study notes: alignment and read-past-end assumptions are explicit ABI/precondition constraints; misuse returns false or hits debug assertions rather than silently fixing alignment.
