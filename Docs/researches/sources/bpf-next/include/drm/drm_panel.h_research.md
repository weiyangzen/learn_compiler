# Research: sources/bpf-next/include/drm/drm_panel.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_panel.h`
Purpose: generic DRM panel abstraction for display panels and dependent “followers”. Important symbols: `drm_panel_funcs` lifecycle hooks (`prepare/enable/disable/unprepare/get_modes/...`), `drm_panel`, follower callback structs, `devm_drm_panel_alloc`, refcount helpers, OF lookup helpers, follower registration APIs, and optional backlight hookup via `drm_panel_of_backlight()`. Dependencies: device tree, backlight, DRM connector types, `kref`, list/mutex; behavior is shaped by `CONFIG_DRM_PANEL`, `CONFIG_OF`, and backlight config macros. Integration role: bridge/panel drivers expose panels through this contract so KMS connectors can discover modes and sequencing; risks are sequencing bugs (`prepare_prev_first`, backlight timing), follower ordering, and mixing managed/manual lifetime rules. Study notes: compare panel call order here with actual bridge/connector helper paths.
