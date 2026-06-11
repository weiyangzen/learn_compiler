# Research: sources/bpf-next/include/linux/aperture.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/aperture.h`
- Purpose: helpers for removing conflicting framebuffer/VGA owners before a new graphics driver claims an aperture.
- Important symbols: `devm_aperture_acquire_for_platform_device()`, `aperture_remove_conflicting_devices()`, `__aperture_remove_legacy_vga_devices()`, `aperture_remove_conflicting_pci_devices()`, and convenience wrapper `aperture_remove_all_conflicting_devices()`.
- Dependencies/integration: used by DRM/fb drivers; fully stubbed out when `CONFIG_APERTURE_HELPERS` is disabled.
- Risks/study notes: the convenience “remove all” helper targets the whole address space and is intentionally broad; stubbed success returns can hide missing conflict-removal on unsupported builds.
