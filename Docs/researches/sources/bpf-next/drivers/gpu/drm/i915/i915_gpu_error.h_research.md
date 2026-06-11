# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gpu_error.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gpu_error.h`
Purpose and integration: shared type and API definitions for GPU error capture and export.

Important symbols/config: defines all capture structs: `i915_vma_coredump`, `i915_request_coredump`, `intel_engine_coredump`, `intel_ctb_coredump`, `intel_gt_coredump`, `i915_gpu_coredump`, `i915_gpu_error`, and the serializer buffer. It also defines `CORE_DUMP_FLAG_IS_GUC_CAPTURE`, reset counters/helpers, reference helpers, and configuration-gated stubs when `CONFIG_DRM_I915_CAPTURE_ERROR` is disabled.

Risks and study notes: the shape of these structs explains most of the serializer output in `i915_gpu_error.c`. The header also shows which features disappear entirely behind config stubs, which is important when tracing call reachability.
