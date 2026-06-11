# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_vma_resource.c

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vma_resource.c`
- Purpose: manages `i915_vma_resource`, a snapshot of bind state that survives past VMA lifetime events until async unbind completes.
- Important symbols: `i915_vma_resource_unbind()` publishes an unbind fence and inserts the resource into the VM pending-unbind interval tree if it cannot complete immediately; `i915_vma_resource_bind_dep_sync()` / `_await()` block or chain new binds against overlapping pending unbinds; `i915_vma_resource_unbind_work()` performs backend `unbind_vma()`.
- Dependencies/configuration: uses dma-fence, `i915_sw_fence`, VM mutex protection, runtime PM wakerefs, interval-tree helpers, and refcounted SG tables. Uses workqueues for deferred unbind execution.
- Integration role: solves overlap hazards between old unbinds and new binds in the same VA range, especially for async unbind.
- Risks: removal from the interval tree happens from worker context after fence completion, so callers must not hold `vm->mutex` while waiting globally; `hold_count`, fence refs, and `vm` lifetime must stay synchronized.
- Study notes: focus on the interval tree macros and the split between fence publication, signalling hold/release, and actual PTE rewrite. The “pending unbinds” model is the key abstraction.
