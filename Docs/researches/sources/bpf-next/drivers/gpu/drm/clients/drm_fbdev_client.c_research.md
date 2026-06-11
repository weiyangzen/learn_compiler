# Research: sources/bpf-next/drivers/gpu/drm/clients/drm_fbdev_client.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/clients/drm_fbdev_client.c`
- Purpose: implements the fbdev-emulation DRM client on top of `drm_fb_helper`.
- Important symbols/config: `drm_fbdev_client_funcs` wires free/unregister/restore/hotplug/suspend/resume into DRM client infrastructure; `drm_fbdev_client_setup()` chooses `color_mode` from explicit format or `preferred_depth`, allocates/prepares `drm_fb_helper`, initializes/registers the client, and relies on later hotplug to finish initial config.
- Dependencies/integration/risk/study notes: depends on fb helper and client subsystems; integration role is selected by `drm_client_setup()` when fbdev is active; risks are split initialization across setup/hotplug paths, warnings rather than hard failures if device already registered/fb_helper exists, and depth/bpp mapping still uses legacy color-mode concepts.
