# Research: sources/bpf-next/drivers/gpu/drm/bridge/ti-tdp158.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/ti-tdp158.c`
- Purpose: minimal DRM bridge wrapper for TI TDP158 that powers regulators and asserts an enable GPIO around bridge enable/disable.
- Important symbols/config: `struct tdp158` stores next bridge, `enable`, `vcc`, `vdd`; `tdp158_enable()`/`tdp158_disable()` only manage supplies and GPIO; `tdp158_attach()` chains to downstream bridge.
- Dependencies/integration/risk/study notes: I2C probe uses `devm_drm_bridge_alloc`, `devm_drm_of_get_bridge`, regulators, and optional GPIO; integration role is a transparent bridge in a DRM chain; risks are very limited feature coverage (no mode validation, no status/EDID/HPD handling), regulator disable errors ignored, and no sequencing delays/checks.
