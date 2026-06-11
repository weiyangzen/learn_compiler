# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_cts.h

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_cts.h`
- Purpose: public prototypes for DP CTS/test-pattern helpers.
- Important symbols: `dp_handle_automated_test`, `dp_set_test_pattern`, `dp_set_preferred_link_settings`, `dp_set_preferred_training_settings`.
- Dependencies: `link_service.h` for core link and training types.
- Integration role: interface consumed by other link-management code when handling compliance events or debug overrides.
- Risks/study notes: header exposes operational entry points but no state model; behavior depends heavily on mutable `struct dc_link`.
