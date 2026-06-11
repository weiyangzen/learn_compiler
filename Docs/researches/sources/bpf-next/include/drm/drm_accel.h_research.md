# Research: sources/bpf-next/include/drm/drm_accel.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/drm_accel.h`
- Purpose: core public header for the DRM “accel” minor class, including device-node constants, default fops macros, and Kconfig-gated core entry points.
- Important symbols: `ACCEL_MAJOR`, `ACCEL_MAX_MINORS`, `DRM_ACCEL_FOPS`, `DEFINE_DRM_ACCEL_FOPS()`, and exported core hooks like `accel_core_init()`, `accel_open()`, `accel_debugfs_register()`, plus `accel_minors_xa` when enabled.
- Dependencies/integration: builds on generic DRM file operations and GEM mmap. Drivers assign the generated fops to `drm_driver.fops` for accelerator-class devices.
- Risks: the fops macro bakes in specific DRM/GEM behavior; drivers with nonstandard open/mmap expectations must override carefully. Disabled-config stubs intentionally make core init succeed, so feature absence can be silent.
- Study notes: this header is mostly subsystem plumbing. The important design point is that accelerators get their own major/minor namespace but reuse standard DRM file-IO paths.
