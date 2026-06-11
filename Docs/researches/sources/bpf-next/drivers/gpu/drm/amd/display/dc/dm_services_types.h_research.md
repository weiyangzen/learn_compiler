# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_services_types.h

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_services_types.h`
- Purpose/integration: shared data-model/types for DM services, especially PP clock states, watermark descriptors, display configuration, ACPI brightness caps, DMUB wait types, and PHY transition payloads.
- Key symbols/deps: enums `dm_pp_clock_type`, `dm_pp_clocks_state`, `dm_dmub_wait_type`, structs like `dm_pp_display_configuration`, `dm_pp_wm_sets_with_clock_ranges`, `dm_acpi_atif_backlight_caps`, and `dm_process_phy_transition_init_params`.
- Risks/study notes: this header defines many control-plane payloads consumed across PP/SMU/ACPI/DMUB boundaries; field units vary (`khz`, `us`, percentages, enum-encoded IDs), so unit mismatches are a common audit point.
