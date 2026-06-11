# Research: sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock_crtc.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock_crtc.c`
- Purpose: creates dummy VC4 CRTCs backed by real VC4 atomic-check/state functions for tests.
- Important symbols: `vc4_dummy_crtc_helper_funcs`, `vc4_dummy_crtc_funcs`, `vc4_mock_pv`.
- Dependencies/configuration: uses core VC4 functions `vc4_crtc_atomic_check`, `vc4_crtc_destroy_state`, `vc4_crtc_duplicate_state`, `vc4_crtc_reset`, and internal initializer `__vc4_crtc_init`.
- Integration role: lets KUnit exercise actual VC4 CRTC state logic while skipping hardware init.
- Risks: tightly coupled to internal VC4 init signatures; changes in `__vc4_crtc_init` or state ops will ripple into tests.
- Study notes: memory is `drmm_kzalloc`-managed under the mock DRM device.
