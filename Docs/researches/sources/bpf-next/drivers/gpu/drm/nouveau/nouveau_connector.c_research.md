# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_connector.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_connector.c`
- Purpose: DRM connector implementation for detection, EDID acquisition, property handling, mode enumeration/validation, HPD/DP IRQ processing, AUX transfer wiring, and connector object creation.
- Important symbols/config: module params `tv_disable`, `ignorelid`, `duallink`, `hdmimhz`; property handlers `nouveau_conn_atomic_{get,set}_property`, detect paths `nouveau_connector_detect()` and `_detect_lvds()`, mode path `nouveau_connector_get_modes()`/`_mode_valid()`, and constructor `nouveau_connector_create()`.
- Dependencies/integration: consumes BIOS-derived LVDS/TMDS data, encoder/I2C/DP helpers, runtime PM, ACPI lid/EDID, switcheroo DDC, NVIF connector events, and display property objects created in `nouveau_display.c`.
- Risks/study notes: connector behavior is highly cross-layer: DCB type decides detection path, BIOS flags decide LVDS fallback strategy, and DP/eDP require AUX+CEC+IRQ handling. Good study path: detection flow, native-mode/depth selection, mode validation, then creation/event hookup.
