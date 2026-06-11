# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_debugfs_params.c

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_debugfs_params.c`
- Purpose: generic debugfs export of display module parameters from `display->params`.
- Important symbols/configuration: typed show/open/write handlers for `int` and `unsigned int`; `_Generic`-based `_intel_display_param_create_file()` dispatches to bool/int/uint/ulong/string creators; `INTEL_DISPLAY_PARAMS_FOR_EACH(REGISTER)` drives registration.
- Dependencies: `debugfs`, DRM driver name, `intel_display_core.h`, `intel_display_params.h`.
- Integration role: builds a `<driver>_params` debugfs directory and exposes each display parameter with its configured mode.
- Risks: writes go directly to live parameter storage with minimal validation beyond numeric/bool parsing; type coverage is hardcoded in `_Generic`, so new parameter types need explicit support; `debugfs_create_file_unsafe()` assumes callers accept debugfs lifetime rules.
- Study notes: this file is a good example of macro-driven parameter reflection inside the kernel without separate metadata tables.
