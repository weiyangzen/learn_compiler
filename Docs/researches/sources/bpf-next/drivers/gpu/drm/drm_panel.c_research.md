# Research: sources/bpf-next/drivers/gpu/drm/drm_panel.c

Source group: `group-001635-e8169a3f28e8`
Grouped report: `Docs/researches/groups/group-001635-e8169a3f28e8_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_panel.c`
- Purpose: generic DRM panel registry and lifecycle helpers, plus optional panel follower and backlight integration.
- Important symbols: `drm_panel_init()`, `drm_panel_add()/remove()`, power-sequencing helpers `drm_panel_prepare()/unprepare()/enable()/disable()`, lookup helpers `of_drm_find_panel()` and `find_panel_by_fwnode()`, follower API `drm_panel_add_follower()/remove_follower()`, and managed allocator `__devm_drm_panel_alloc()`.
- Dependencies/configuration: depends on backlight class support, device tree / fwnode lookup, DRM connector/panel abstractions, and per-panel callback table `drm_panel_funcs`. OF-specific helpers are gated by `CONFIG_OF`; backlight helper by `CONFIG_BACKLIGHT_CLASS_DEVICE`.
- Integration role: central registry for panel providers so display drivers and follower devices can find and coordinate with a panel object without direct driver coupling.
- Risks: registry lookup is global and lock-based; `of_drm_find_panel()` and fwnode lookup return raw panel pointers without taking a panel refcount; prepare/enable paths ignore follower callback failures except logging; repeated prepare/enable/disable/unprepare calls only warn.
- Study notes: follower callbacks run while `panel->follower_lock` is held and are ordered around panel callbacks; `drm_panel_of_backlight()` wires automatic backlight toggling into enable/disable without driver-specific code.
