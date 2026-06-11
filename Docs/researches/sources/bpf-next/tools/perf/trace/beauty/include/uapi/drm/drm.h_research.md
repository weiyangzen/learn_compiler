# Research: sources/bpf-next/tools/perf/trace/beauty/include/uapi/drm/drm.h

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/drm/drm.h`
Purpose: vendored DRM UAPI header providing ioctl numbers, enums, structs, capabilities, and event definitions used by DRM-related beautifier generation. Important content for this subset is `DRM_COMMAND_BASE`, the many `DRM_IOCTL_*` definitions, and device/generic ioctl numbering boundaries that `drm_ioctl.sh` scrapes. Risk/study notes: it is a high-churn UAPI header with substantial ABI surface, so generated ioctl-name coverage depends on periodically resyncing this copy and any companion driver headers such as `i915_drm.h`.
