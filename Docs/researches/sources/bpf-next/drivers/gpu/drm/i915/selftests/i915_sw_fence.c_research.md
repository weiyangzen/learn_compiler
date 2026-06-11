# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_sw_fence.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_sw_fence.c`
Purpose: mock selftests for the software-fence dependency graph and completion model.

Important symbols/configuration: helper alloc/free wrappers create `i915_sw_fence` objects with `fence_notify`; tests cover self-completion, DAG cycle detection, simple chains/fans (`AB`, `ABC`, `AB_C`, `C_AB`), long chains, workqueue IPC signaling, timed fences, and wrapping `dma_fence` with timeout/no-timeout semantics.

Dependencies/integration: depends on `i915_sw_fence` APIs, timed fence helpers from `i915_selftest.h`, workqueues/completions, and minimal mock `dma_fence_ops`.

Risks: some behavior is config-dependent (`CONFIG_DRM_I915_SW_FENCE_CHECK_DAG`); timeout tests depend on jiffies rounding and deliberately tolerate scheduling variance.

Study notes: good entry point for understanding how i915 layers a waitable dependency graph over plain software and DMA fences.
