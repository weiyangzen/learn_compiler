# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool_types.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool_types.h`
- Purpose: data layout for buffer-pool state and nodes.
- Important symbols: `struct intel_gt_buffer_pool` with `lock`, `cache_list[4]`, delayed `work`; `struct intel_gt_buffer_pool_node` with `i915_active`, GEM object pointer, age/type/pinned flags, and union for pool/free/RCU chaining.
- Dependencies/integration: shared between implementation and GT type definitions.
- Risks/study notes: unioned fields make node state machine compact but easy to misuse; `u32 pinned` is effectively boolean.
