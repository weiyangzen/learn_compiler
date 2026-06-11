# Research: sources/bpf-next/drivers/platform/surface/surface_platform_profile.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/surface/surface_platform_profile.c`
- Purpose: SSAM-based platform profile driver that maps Surface thermal/fan EC profiles to Linux `platform_profile`.
- Important symbols: `ssam_tmp_profile` and `ssam_fan_profile` enums encode firmware values; `ssam_platform_profile_device` stores `ssam_device`, returned platform-profile device, and `has_fan` property.
- Integration role: binds SSAM device `SSAM_SDEV(TMP, SAM, 0x00, 0x01)`, registers `platform_profile` ops, and optionally mirrors the profile into FAN module settings when `"has_fan"` is true.
- Dependencies: SSAM request macros, `linux/platform_profile.h`, firmware device properties.
- Risks: TMP and FAN profile values intentionally differ; mapping bugs would be silent but user-visible. `profile_set` updates TMP first, FAN second, so failures after TMP succeeds can leave the system partially updated.
- Study notes: read the conversion helpers first; they define the ABI contract between Linux platform-profile options and EC-specific values.
