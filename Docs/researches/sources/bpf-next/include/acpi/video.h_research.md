# Research: sources/bpf-next/include/acpi/video.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/video.h`
- Purpose: Linux ACPI video/backlight interface covering brightness descriptors, notification codes, backlight-policy selection, EDID retrieval, and registration hooks.
- Important symbols: `struct acpi_video_device_brightness`, `enum acpi_backlight_type`, `ACPI_VIDEO_NOTIFY_*`, `acpi_video_get_backlight_type()`, `acpi_video_backlight_use_native()`, and table/EDID helpers.
- Dependencies/integration: config-gated by `CONFIG_ACPI_VIDEO`; integrates with GPU drivers and ACPI video-detect policy. The comments explicitly warn that `acpi_video_backlight_use_native()` has side effects and must only be called by GPU drivers.
- Risks/study notes: the side-effectful policy query is the biggest trap here. Stubs on config-off builds bias toward vendor/native assumptions, which affects how drivers choose backlight registration paths.
