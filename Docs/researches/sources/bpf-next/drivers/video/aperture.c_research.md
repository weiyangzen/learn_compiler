# Research: sources/bpf-next/drivers/video/aperture.c

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/aperture.c`
- Provides aperture ownership tracking and forced handoff for framebuffer memory so real GPU/display drivers can evict firmware or generic framebuffer drivers.
- Main mechanics: global `apertures` list guarded by `apertures_lock`; `devm_aperture_acquire_for_platform_device()` registers ownership plus a detach callback; `aperture_remove_conflicting_devices()` and `aperture_remove_conflicting_pci_devices()` call `sysfb_disable()` and detach overlapping owners, with special VGA cleanup via `__aperture_remove_legacy_vga_devices()`.
- Risks/study notes: overlap checks and detach happen under one global mutex, and detach currently assumes platform-device unregister semantics for generic framebuffer owners; note the intentional `ap->dev = NULL` handoff marker and the PCI path’s extra VGA-console eviction behavior.
