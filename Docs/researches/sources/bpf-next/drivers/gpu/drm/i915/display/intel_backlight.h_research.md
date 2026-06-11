# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_backlight.h

Source group: `group-001647-b91224bedd7e`
Grouped report: `Docs/researches/groups/group-001647-b91224bedd7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_backlight.h`
- Purpose: exported backlight API for the display subsystem.
- Important symbols/configuration: declares initialization/setup/teardown, enable/update/disable, ACPI brightness setter, raw PWM setter, inversion and conversion helpers, plus optional backlight class device registration guarded by `CONFIG_BACKLIGHT_CLASS_DEVICE`.
- Dependencies: forward declarations only; implementation is in `intel_backlight.c`.
- Integration role: gives other display code a small, backend-agnostic interface for panel brightness handling.
- Risks: several functions assume `intel_backlight_init_funcs()` and `intel_backlight_setup()` already established panel backlight state.
- Study notes: the conditional inline stubs keep callers simple when the backlight class device is disabled.
