# Research: sources/bpf-next/include/drm/drm_module.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_module.h`
- Purpose: module-registration helpers for DRM PCI and platform drivers.
- Important symbols: `drm_module_pci_driver`, `drm_module_pci_driver_if_modeset`, and `drm_module_platform_driver`, backed by inline register/unregister helpers that consult `drm_firmware_drivers_only()`.
- Dependencies/integration: depends on PCI/platform driver APIs and `drm_drv.h`.
- Integration role: reduces module boilerplate while honoring global DRM policy around firmware-only driver mode.
- Risks/study notes: `drm_module_pci_driver_if_modeset()` is explicitly deprecated and preserved for existing drivers only. The helper short-circuits registration with `-ENODEV` based on either global DRM state or the per-driver `modeset` parameter.
