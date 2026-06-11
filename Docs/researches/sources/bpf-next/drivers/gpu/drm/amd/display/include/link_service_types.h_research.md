# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/link_service_types.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/link_service_types.h`
Purpose: DisplayPort/eDP link-training and MST support types.

Important symbols/configuration: DP power and eDP revision enums; bandwidth-efficiency constants; `struct link_training_settings` with requested link settings, per-lane voltage/pre-emphasis/post-cursor arrays, training pattern selections, wait/loop limits, LTTPR mode flags, and mutable training-state arrays (`hw_lane_settings`, `dpcd_lane_settings`); DP test-pattern enums/macros; `union dpcd_training_lane_set`; MST allocation table structs.

Dependencies/integration: includes `grph_object_id.h`, `dal_types.h`, `irq_types.h`; depends on many external DP/DC types (`dc_link_settings`, `dc_lane_settings`, `dpcd_training_lane`, etc.). Used by link-training code and MST bandwidth programming.

Risks: header explicitly mixes immutable “settings” with mutable training state and marks that as technical debt; bitfield union depends on endian macros; test-pattern enum is broad and transport-specific.

Study notes: this is the contract surface for DP training policy and MST payload representation.
