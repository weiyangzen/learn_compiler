# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_drv.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_drv.c`
- Purpose: Linux platform-driver wrapper around Komeda device/KMS objects.
- Important symbols/configuration: `struct komeda_drv`, `komeda_platform_probe/remove/shutdown`, OF match table for `"arm,mali-d71"`, `"arm,mali-d32"`, `"armchina,linlon-d6"`, PM callbacks, `drm_module_platform_driver`.
- Dependencies/integration: creates `komeda_dev`, enables runtime PM, attaches KMS, and starts DRM client setup; delegates actual hardware logic to core files.
- Risks/study notes: probe/remove are straightforward, but PM behavior depends on whether runtime PM is enabled. This is the entry point to study when tracing module load/unload and compatible matching.
