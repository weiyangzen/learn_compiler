# Research: sources/bpf-next/drivers/platform/chrome/chromeos_privacy_screen.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/chromeos_privacy_screen.c`
ACPI-backed DRM privacy-screen provider for `GOOG0010`. It implements `drm_privacy_screen_ops` by calling a fixed GUID `_DSM` for get/enable/disable operations, then registers/unregisters a DRM privacy-screen device in probe/remove. Dependencies are ACPI DSM evaluation and DRM privacy-screen core. Study note: state is mirrored directly from firmware; unsupported/bad DSM responses become log noise plus generic errors rather than fallback behavior.
