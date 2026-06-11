# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_encoders.c

Source group: `group-001789-86fc15e1991e`
Grouped report: `Docs/researches/groups/group-001789-86fc15e1991e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_encoders.c`
- Purpose: Encoder/connector topology helpers, clone mask computation, backlight setup, active-device tracking, panel timing fixups, and digital/dual-link capability decisions.
- Important symbols/configuration: `radeon_setup_encoder_clones()`, `radeon_get_encoder_enum()`, `radeon_link_encoder_connector()`, `radeon_encoder_set_active_device()`, `radeon_get_connector_for_encoder*()`, `radeon_get_external_encoder()`, `radeon_panel_mode_fixup()`, `radeon_dig_monitor_is_duallink()`, `radeon_encoder_is_digital()`. Module param consumed: `radeon_backlight`.
- Dependencies: DRM connector/encoder lists, EDID/display-info fields, ACPI video backlight registration, ATOM/legacy backlight helpers, and Radeon connector/encoder private structs.
- Integration role: Bridges BIOS-derived connector/device bitmasks into DRM object relationships and runtime decisions about which encoder is active, whether native/GPU backlight should exist, and whether digital links need dual-link handling.
- Risks: Logic is highly table/quirk driven by `devices` bitmasks and family checks. Backlight policy mixes module-param override, device quirk, platform guard, and BIOS type; failures may silently fall back to ACPI video.
- Study notes: Track the distinction between `devices`, `active_device`, and connector `devices`. Many later display decisions depend on this mapping being correct.
