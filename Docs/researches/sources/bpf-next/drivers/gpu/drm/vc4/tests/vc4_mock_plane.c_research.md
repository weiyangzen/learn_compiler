# Research: sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock_plane.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock_plane.c`
- Purpose: provides a minimal primary-plane creator for KUnit mock devices.
- Important symbols: `vc4_dummy_plane`.
- Dependencies/configuration: uses `drm_kunit_helper_create_primary_plane`.
- Integration role: simple building block consumed by mock CRTC construction.
- Risks: intentionally only supports `DRM_PLANE_TYPE_PRIMARY`, enforced by `KUNIT_ASSERT_EQ`.
- Study notes: no VC4-specific plane logic is modeled here.
