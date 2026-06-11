# Research: sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock_output.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock_output.c`
- Purpose: creates dummy encoders/connectors and provides atomic helpers to enable or disable outputs in a test atomic state.
- Important symbols: `vc4_dummy_output`, `vc4_mock_atomic_add_output`, `vc4_mock_atomic_del_output`, `default_mode`.
- Dependencies/configuration: uses DRM atomic state helpers, connector/encoder init helpers, and `vc4_find_encoder_by_type` plus `vc4_find_crtc_for_encoder`.
- Integration role: convenient test-side API to express “enable output X” without hand-writing connector/CRTC state assembly.
- Risks: default mode is fixed to a simple 640x480 mode, so tests using these helpers are about routing/resource assignment rather than mode timing variety.
- Study notes: add-output sets both connector->crtc binding and `crtc_state->active`; delete-output clears mode and detaches connector.
