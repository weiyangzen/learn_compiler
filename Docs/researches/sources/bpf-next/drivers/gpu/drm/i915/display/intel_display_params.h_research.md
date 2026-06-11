# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_params.h

Source group: `group-001654-e6ba7b10e23d`
Grouped report: `Docs/researches/groups/group-001654-e6ba7b10e23d_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_params.h`
- Purpose: declarative schema for all display module parameters and the compact API for dumping/copying/freeing them.
- Important symbols: `INTEL_DISPLAY_PARAMS_FOR_EACH(param)` is the central X-macro list; `struct intel_display_params` is generated from it; exported helpers are `intel_display_params_dump()`, `intel_display_params_copy()`, `intel_display_params_free()`.
- Configuration content: the list records type, name, default value, and intended debugfs mode. Notable knobs visible here include power-state control (`enable_dc`, `disable_power_well`), PSR/fbc toggles, DMC/firmware paths, MST, DPCD backlight, and test-only flags.
- Dependencies: only `linux/types.h` and forward declaration of `struct drm_printer`; most behavior is implemented in the `.c`.
- Integration role: this header is the contract shared by module-param registration code and the broader display stack that reads `display->params`.
- Risks: the trailing backslash at the end of the macro list means edits must be careful; the comment explicitly says debugfs mode `0` suppresses debugfs file creation, so consumers rely on that convention even though enforcement is elsewhere.
- Study notes: if a new parameter is added, this is the first place to inspect; the X-macro is the source of truth for defaults and field layout.
