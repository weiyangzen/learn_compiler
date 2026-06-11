# Research: sources/bpf-next/drivers/gpu/drm/drm_client.c

Source group: `group-001627-98ed060ed774`
Grouped report: `Docs/researches/groups/group-001627-98ed060ed774_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_client.c`
- Purpose: core support for in-kernel DRM clients such as fbdev emulation or bootsplash, covering client lifetime, internal `drm_file` ownership, and simple framebuffer-backed client buffers.
- Important symbols/configuration: `drm_client_init()` requires `DRIVER_MODESET` and `driver->dumb_create`, creates modeset storage and opens an internal file; `drm_client_register()` adds the client to `dev->clientlist` and immediately triggers a hotplug callback if present; `drm_client_release()` frees modeset state, closes the file, optionally calls `funcs->free`, and drops the device reference.
- Buffer management: `drm_client_buffer_create()` wraps `drm_mode_addfb2()` around an existing GEM handle; `drm_client_buffer_create_dumb()` allocates a dumb buffer, creates an FB, then destroys the handle to avoid circular export dependencies while keeping object references alive; `drm_client_buffer_delete()` unmaps, removes the FB, drops the GEM ref, and frees the wrapper.
- Mapping/flush helpers: `drm_client_buffer_vmap_local()/vunmap_local()` use GEM object locking for short-lived mappings; `drm_client_buffer_vmap()/vunmap()` use regular GEM vmap helpers; `drm_client_buffer_flush()` forwards damage to `fb->funcs->dirty`.
- Dependencies/integration role: integrates with GEM, FB, dumb-buffer ioctls, internal DRM file tracking, and the separate client modeset/event helpers.
- Risks/study notes: registration runs the client hotplug callback while holding `clientlist_mutex`; buffer helpers assume `fb->obj[0]` is the relevant backing object; `drm_client_buffer_vmap_local()` must be paired with `vunmap_local()` to release the GEM lock.
