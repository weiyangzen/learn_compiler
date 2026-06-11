# Research: sources/bpf-next/drivers/gpu/drm/adp/Kconfig

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/adp/Kconfig`
Configuration entry for Apple pre-DCP display controllers: `DRM_ADP` depends on `DRM && OF && ARM64` plus `ARCH_APPLE || COMPILE_TEST`, and selects bridge/KMS/DMA/MIPI/panel/videomode helpers needed by the driver pair. Its role is to gate the Apple Display Pipe DRM/MIPI implementation. Risk is modest but the selects show it is tightly coupled to bridge-based atomic KMS plumbing. Study note: this is a non-desktop/touchbar-oriented driver, as the help text states.
