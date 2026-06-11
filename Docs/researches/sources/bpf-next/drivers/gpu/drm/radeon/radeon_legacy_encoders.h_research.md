# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_encoders.h

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_encoders.h`
- Purpose: small header exposing legacy encoder construction and backlight initialization APIs.
- Important symbols/configuration: `radeon_legacy_backlight_init` and `radeon_add_legacy_encoder`.
- Dependencies/integration/risk notes: acts as a narrow declaration surface for the larger legacy encoder implementation; no policy or data types are introduced here.
