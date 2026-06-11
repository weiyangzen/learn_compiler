# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_kms.h

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_kms.h`
- Purpose: tiny private header exporting KMS vblank entry points.
- Important symbols/configuration: declares `radeon_get_vblank_counter_kms`, `radeon_enable_vblank_kms`, and `radeon_disable_vblank_kms`.
- Dependencies/integration/risk notes: this is a narrow boundary between generic DRM KMS code and Radeon-specific vblank implementation; no local policy beyond the include guard.
