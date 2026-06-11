# Research: sources/bpf-next/drivers/gpu/drm/tegra/gr3d.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/gr3d.c`
- Purpose: host1x/DRM client driver for the 3D engine, similar to GR2D but with more elaborate clock/reset/power-domain handling and a much larger address-register bitmap.
- Important symbols: `gr3d_init()/exit()`, `gr3d_is_addr_reg()`, `gr3d_power_up_legacy_domain()`, `gr3d_init_power()`, runtime PM callbacks, `gr3d_addr_regs[]`, SoC descriptors with `num_clocks/num_resets`.
- Dependencies/integration: integrates host1x, DRM submit path, reset bulk APIs, clock bulk APIs, OPP, PM domains / legacy powergates, and firewall validation.
- Risks/study notes: power sequencing supports both modern GENPD DTs and older manual powergating paths; that split is a likely maintenance hotspot. Unlike GR2D, there is no `is_valid_class` hook, so firewall class validity falls back to exact base class matching.
