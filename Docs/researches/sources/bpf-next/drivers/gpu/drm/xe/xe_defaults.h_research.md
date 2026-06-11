# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_defaults.h

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_defaults.h`
- Purpose: centralizes compile-time/default policy constants for the driver.
- Important symbols/configuration: defaults for GuC log level, display probing, VRAM BAR sizing, force-probe string, max VFs, PF admin-only mode, wedged mode/string, and SVM notifier size.
- Dependencies: `xe_device_types.h` for `XE_WEDGED_MODE_*`.
- Integration role: shared default source used by configfs, probe, and general initialization code.
- Risks: defaults are Kconfig-sensitive (`CONFIG_DRM_XE_DEBUG`, `CONFIG_DRM_XE_DISPLAY`, `CONFIG_DRM_XE_FORCE_PROBE`) and therefore build-dependent.
- Study notes: this file explains many “default if not overridden” paths elsewhere, especially configfs and wedge behavior.
