# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_connector.c

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_connector.c`
- Purpose: common Intel connector allocation, lifetime, mode-update, hotplug-retry work, and connector-property attachment code.
- Important symbols/configuration: `intel_connector_alloc()/free()/destroy()`, `intel_connector_queue_modeset_retry_work()`, EDID helpers, and property attachers for audio, broadcast RGB, aspect ratio, colorspace, and scaling mode.
- Dependencies/integration: sits between DRM connector core and Intel subsystems like panel, HDCP, debugfs, and encoder attachment; reused by concrete connector drivers such as CRT/HDMI/DP.
- Risks/study notes: initialization intentionally over-allocates connector state as `intel_digital_connector_state`, then relies on later replacement if a smaller state is sufficient. The retry work uses connector refcounting carefully; mismatched queue/cancel behavior would leak or underflow references.
