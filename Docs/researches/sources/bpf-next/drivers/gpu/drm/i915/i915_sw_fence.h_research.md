# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence.h`
- Purpose: public interface for software fences.
- Important symbols/config: `struct i915_sw_fence`, `enum i915_sw_fence_notify`, init/reinit/commit APIs, await APIs for SW fence / dma-fence / reservation, state helpers `i915_sw_fence_signaled()` and `i915_sw_fence_done()`, `i915_sw_fence_set_error_once()`.
- Dependencies/integration: used broadly inside i915 for internal phase sequencing where dma-fence is too heavyweight or externally visible.
- Risks/study notes: callback `fn` is mandatory; callers must understand that `commit()` both activates and completes the initial self-reference, so outstanding awaits control eventual callback timing.
