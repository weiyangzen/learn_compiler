# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_base.c

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_base.c`
Purpose: main Matrox fbdev PCI driver handling board detection, resource mapping, mode validation, fb registration, panning, color maps, IRQ/vblank, ioctl surface, boot/module parameters, and plugin-driver coordination. Important symbols: `matroxfb_probe()`, `initMatrox2()`, `matroxfb_set_par()`, `matroxfb_decode_var()`, `matroxfb_ioctl()`, `matroxfb_enable_irq()/wait_for_sync()`, board tables `dev_list[]`, and plugin registries `matroxfb_register_driver()/unregister_driver()`. Dependencies/integration: central hub for all Matrox submodules, PowerMac `macmodes` on PPC, fbdev core, PCI/resource APIs, aperture eviction, WC mappings, and secondary drivers like Maven/I2C/CRTC2/G450 helpers. Risks/study notes: very stateful global/module-option behavior, many hardware-family branches packed into one file, hotplug/remove logic relies on deferred destruction while users remain, and framebuffer mode selection mixes VESA-style defaults, monitor limits, and platform-specific overrides.
