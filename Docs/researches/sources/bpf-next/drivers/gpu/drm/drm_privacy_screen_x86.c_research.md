# Research: sources/bpf-next/drivers/gpu/drm/drm_privacy_screen_x86.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_privacy_screen_x86.c`
- Purpose: x86-specific bootstrap for the privacy-screen lookup table, auto-detecting known providers and registering one static lookup entry at init time.
- Important symbols/config: gated by `CONFIG_X86`; optional detectors behind `CONFIG_THINKPAD_ACPI` and `CONFIG_CHROMEOS_PRIVACY_SCREEN`; `drm_privacy_screen_lookup_init()` selects the first matching provider and copies it into `arch_lookup`, `..._exit()` removes it.
- Dependencies/integration/risks: uses ACPI discovery (`acpi_get_devices`, `acpi_evaluate_integer`, `acpi_dev_present`) and feeds results into the generic lookup list from `drm_privacy_screen.c`. Study notes: only one provider is registered, and the data table is `__initconst` so a writable copy is required. Risk is narrow platform coverage and hard-coded provider names.
