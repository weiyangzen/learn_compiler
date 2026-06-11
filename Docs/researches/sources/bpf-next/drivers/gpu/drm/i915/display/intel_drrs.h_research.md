# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_drrs.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_drrs.h`
Exports DRRS capability checks, activation hooks, frontbuffer notifications, and debugfs setup. The header shows DRRS is CRTC-centered and connector-informed (`intel_drrs_connector_debugfs_add()`), but all behavior is implemented elsewhere; study it with panel DRRS capability discovery and frontbuffer invalidation sources.
