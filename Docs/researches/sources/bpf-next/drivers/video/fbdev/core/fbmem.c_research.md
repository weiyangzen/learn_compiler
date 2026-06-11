# Research: sources/bpf-next/drivers/video/fbdev/core/fbmem.c

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fbmem.c`
- Purpose: core fbdev registry and mode-management layer; owns `registered_fb[]`, `/dev/fb*` class lifecycle, common helpers for color depth, pixmap staging, panning, blanking, registration/unregistration, and suspend coordination.
- Important symbols: `register_framebuffer()/unregister_framebuffer()`, `devm_register_framebuffer()`, `get_fb_info()/put_fb_info()`, `fb_set_var()`, `fb_pan_display()`, `fb_blank()`, `fb_set_suspend()`, globals `fb_class`, `registered_fb[]`, `num_registered_fb`, `registration_lock`.
- Dependencies/integration: bridges low-level fb drivers and fbcon. Registration calls `fb_device_create()`, updates modelists, and finally `fbcon_fb_registered()`. Unregistration unbinds console state, destroys sysfs device, notifies fbcon, and drops the final refcount.
- Concurrency/build notes: protected by `registration_lock` plus per-`fb_info` locks; module/init path creates class, procfs, chrdev, and then calls `fb_console_init()`. `fb_set_var()` also consults fbcon requirements through `fbcon_get_requirement()`.
- Risks: `fb_set_var()` mutates `info->var` before `fb_set_par()` and rolls back on failure; capability checking depends on driver-implemented `fb_get_caps`; lifetime/refcount bugs here would affect all fbdev clients. `do_register_framebuffer()` assumes driver-populated `fb_info` is internally consistent.
- Study notes: this is the central fbdev subsystem file; read it before fbcon if you want the device-model and mode-setting context.
