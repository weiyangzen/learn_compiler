# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_panel.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_panel.h`
- Purpose: panel helper API for mode selection, registration, and power notifications.
- Important symbols: init/fini/register/unregister, mode/fixed-mode helpers, detect/use_ssc, compute/validate, VBT/EDID fixed-mode adders, prepare/unprepare.
- Dependencies/integration: central header for LVDS/eDP/DSI panel-related paths.
- Risks/study notes: no implementation logic here; useful map of available panel operations.
