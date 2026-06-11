# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_connector.h

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_connector.h`
- Purpose: connector-side types, property-state model, helper APIs, and backlight stubs.
- Important symbols/config: `struct nouveau_conn_atom` stores atomic/non-atomic connector properties for dithering, scaling/underscan, and procamp; enum values are intentionally encoded to match NV50/GF119 hardware register values. `struct nouveau_connector` adds NVIF connector/events, DP AUX, detected encoder, EDID/native mode, and embedded non-atomic property state.
- Dependencies/integration: used by connector/display/encoder code and DP/backlight helpers. `nouveau_conn_atom()` and `nouveau_connector()` are key accessors.
- Risks/study notes: the “same struct for atomic and legacy paths” design simplifies property code but means non-atomic modeset code still depends on atomic-style state layout.
