# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_vma_resource.h

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vma_resource.h`
- Purpose: type definitions and API for VMA bind/unbind resource snapshots.
- Important symbols: `struct i915_vma_bindinfo` stores async-bind-only inputs; `struct i915_vma_resource` stores unbind fence, dependency fence, VM/range metadata, backend ops/private pointer, and flags like `immediate_unbind`, `needs_wakeref`, `skip_pte_rewrite`; inline `i915_vma_resource_init()` populates the snapshot.
- Dependencies/configuration: depends on dma-fence, refcounting, runtime PM, SG-table wrappers, and backend `i915_vma_ops`.
- Integration role: backend-facing transport object between VMA code and address-space ops, especially when bind/unbind outlive the original call frame.
- Risks: comments note dual-purpose fields and TODOs around `bi`/`private`; lifetime rules are strict because `vm` is non-refcounted inside the resource and only valid until unbind teardown clears it.
- Study notes: the distinction between `start`, `node_size`, `vma_size`, and `guard` mirrors VMA guard-page semantics; `bi.pages_rsgt` is what makes delayed object destruction safe for async paths.
