# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_hdcp_gsc.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_hdcp_gsc.h`
Purpose and integration: declaration header exporting the HDCP GSC interface instance.

Important symbols/config: `extern const struct intel_display_hdcp_interface i915_display_hdcp_interface;`.

Risks and study notes: implementation and all protocol details are in `i915_hdcp_gsc.c`; this header simply publishes the adapter.
