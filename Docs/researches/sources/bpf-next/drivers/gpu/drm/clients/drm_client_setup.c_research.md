# Research: sources/bpf-next/drivers/gpu/drm/clients/drm_client_setup.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/clients/drm_client_setup.c`
- Purpose: common entry point that chooses and initializes the in-kernel DRM client after device registration.
- Important symbols/config: module parameter `active` overrides `CONFIG_DRM_CLIENT_DEFAULT`; `drm_client_setup()` checks `DRIVER_MODESET`, selects fbdev or log client by string comparison, and warns on unknown values; convenience wrappers convert FOURCC or legacy color mode into the same path.
- Dependencies/integration/risk/study notes: depends on driver feature flags, `drm_format_info()`, and optional implementations behind config guards; integration role is the public API drivers call after `drm_dev_register()`; risk is string-based selection with runtime/module-param override and legacy color-mode wrapper kept for compatibility.
