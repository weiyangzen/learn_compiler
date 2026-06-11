# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp.h

Source group: `group-001662-7da9d058e519`
Grouped report: `Docs/researches/groups/group-001662-7da9d058e519_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp.h`
- Purpose: public interface for the display-side HDCP subsystem.
- Important symbols/configuration: `HDCP_ENCRYPT_STATUS_CHANGE_TIMEOUT_MS` centralizes short hardware transition waits; exported entry points cover atomic check, init/cleanup, enable/disable, pipe updates, CP_IRQ handling, component lifecycle, capability query, and debugfs/info reporting.
- Dependencies: forward-declares DRM connector/state, Intel display/encoder/port structures, and `enum port`; implementation lives in `intel_hdcp.c`.
- Integration role: included by connector/encoder code such as HDMI/DP paths to wire HDCP into atomic modeset and hotplug/link maintenance flows.
- Risks and study notes: interface is intentionally narrow; behavior details such as HDCP2 fallback policy and worker scheduling are not visible here and must be read in `intel_hdcp.c`.
