# Research: sources/bpf-next/arch/powerpc/platforms/powermac/backlight.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/backlight.c`
Purpose: common in-kernel backlight mediation for PowerMac laptops, including legacy PMU-facing brightness semantics.

Important symbols/configuration: global `pmac_backlight`, mutex `pmac_backlight_mutex`, worker-based brightness change handlers from interrupt context, `kernel_backlight_disabled` atomic gate, `pmac_has_backlight_type()`, and legacy 0-15 brightness conversion helpers.

Dependencies: backlight core, OF node `"backlight"`, PMU/ADB-related callers elsewhere, exported symbols for other drivers.

Integration role: shared policy layer between platform input/PMU events and the active backlight device driver.

Risks: comments explicitly accept races for queued key events. `pmac_has_backlight_type()` does not check for missing backlight node before `of_property_match_string()`. Backlight disable/enable is reference-counted via atomic inc/dec without saturation checks.

Study notes: key distinction is between modern backlight ops and old PMU-era brightness ABI. Workers exist because some entry points are called in interrupt context.
