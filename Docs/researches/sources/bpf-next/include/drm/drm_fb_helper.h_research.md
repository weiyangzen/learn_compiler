# Research: sources/bpf-next/include/drm/drm_fb_helper.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_fb_helper.h`
Defines the fbdev emulation surface on top of KMS: `drm_fb_helper_surface_size`, callback table `drm_fb_helper_funcs`, main state object `drm_fb_helper`, conversion helper `drm_fb_helper_from_client()`, default fb_ops macro, and the public fbdev-emulation API set. It depends on `linux/fb.h`, DRM client infrastructure, workqueues, mutexes, and optional deferred I/O. This layer bridges DRM/KMS to Linux fbdev userspace and console paths; major risks are locking complexity (`helper->lock` note explicitly calls it messy), deferred setup/hotplug state, and legacy i915-only hooks that should not be copied into new code.
