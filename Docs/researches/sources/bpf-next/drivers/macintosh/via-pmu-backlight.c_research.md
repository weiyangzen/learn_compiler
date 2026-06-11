# Research: sources/bpf-next/drivers/macintosh/via-pmu-backlight.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/via-pmu-backlight.c`
Purpose: PMU-backed backlight implementation using the Linux backlight class.

Important symbols/configuration: brightness curve `bl_curve[FB_BACKLIGHT_LEVELS]`; helpers `pmu_backlight_init_curve()`, `pmu_backlight_curve_lookup()`, `pmu_backlight_get_level_brightness()`; sleep gate `sleeping`; PM callback `pmu_backlight_set_sleep()`.

Dependencies: PMU request API, backlight core, PowerMac backlight helpers, OF machine compatibility checks.

Integration role: registers a platform backlight device `"pmubl"` on supported PMU-based laptops, maps logical brightness to PMU values, and coordinates with suspend/resume.

Risks: curve initialization uses descending min/max values (`0x46` to `0x0E`), so behavior depends on hardware semantics; no `get_brightness` op; initialization includes old-model autosave quirks based on machine compatibility.

Study notes: nonzero brightness first sets level then explicitly powers backlight on; zero brightness only powers it off; autosaved brightness is read using PMU command `0xd9`.
