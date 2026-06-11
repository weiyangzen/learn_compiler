# Research: sources/bpf-next/tools/perf/trace/beauty/drm_ioctl.sh

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/drm_ioctl.sh`
Purpose: emits a static table mapping DRM ioctl command numbers to symbolic names, including core DRM and i915-specific commands. Dependencies are vendored DRM headers and regex/sed extraction of `DRM_IOCTL_*` and `DRM_I915_*`; risk is that it only knows the explicitly scraped headers, so other driver-private ioctl families are invisible unless the script is expanded.
