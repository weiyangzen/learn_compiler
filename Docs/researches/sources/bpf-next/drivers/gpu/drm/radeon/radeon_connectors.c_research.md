# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_connectors.c

Source group: `group-001788-df463c3424f9`
Grouped report: `Docs/researches/groups/group-001788-df463c3424f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_connectors.c`
Purpose: DRM connector implementation for Radeon. It owns detection, EDID retrieval, mode enumeration/validation, connector properties, hotplug handling, and creation of both ATOM and legacy connector objects.

Important symbols/configuration:
- Hotplug and retrain path: `radeon_connector_hotplug()`.
- Color depth policy: `radeon_get_monitor_bpc()` clamps HDMI deep color by ASIC generation, module params, and EDID TMDS limits.
- EDID path: `radeon_connector_get_edid()`, `radeon_connector_free_edid()`, `radeon_ddc_get_modes()`.
- Native panel mode helpers: `radeon_get_native_mode()`, `radeon_fp_native_mode()`, `radeon_fixup_lvds_native_mode()`, `radeon_add_common_modes()`.
- Detection functions per connector class: `radeon_lvds_detect()`, `radeon_vga_detect()`, `radeon_tv_detect()`, `radeon_dvi_detect()`, `radeon_dp_detect()`.
- Property handling: `radeon_connector_set_property()` and `radeon_lvds_set_property()` update encoder state and trigger modesets.
- Constructor entry points: `radeon_add_atom_connector()` and `radeon_add_legacy_connector()` wire helper funcs, DDC, AUX, polling mode, and exposed properties.

Dependencies:
- DRM connector/helper/probe APIs, EDID APIs, DP AUX registration, runtime PM, VGA switcheroo.
- Radeon-side helpers for HPD sensing, DDC probing, DP DPCD/sink type, external bridge setup, audio detection, and BIOS scratch register updates.
- Connector behavior is conditioned on ASIC generation macros such as `ASIC_IS_AVIVO`, `ASIC_IS_DCE*`.

Integration role:
- This is the display-facing glue between encoder objects, I2C/AUX transport, EDID state, user-facing DRM properties, and BIOS scratch bookkeeping.
- The add-connector functions are the handoff point from BIOS parsing/encoder discovery into DRM object registration.

Risks:
- Detection logic is heuristic-heavy: shared DDC lines, broken EDID, HPD-without-DDC retries, hardcoded BIOS EDID fallback, and analog load detect conflicts.
- There is an explicit comment that one `connector->dpms` read is not lock protected.
- Runtime PM failure paths can intentionally report disconnected, which affects behavior on PX/runpm systems.
- Property updates often infer “best” encoder dynamically; wrong encoder selection can misapply state.

Study notes:
- The file is organized by connector type, then by construction paths.
- `use_digital`, `shared_ddc`, `detected_by_load`, and `detected_hpd_without_ddc` are the key state bits for understanding DVI/DP behavior.
- Compare `radeon_add_atom_connector()` vs `radeon_add_legacy_connector()` to see which features exist only on newer BIOS paths.
