# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_modes_test.c

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_modes_test.c`
- Purpose: KUnit validation of analog TV mode generation helpers for NTSC, PAL, and monochrome variants.
- Important symbols: `drm_test_modes_init()`, `drm_test_modes_analog_tv_*()`, and direct comparisons between generic `drm_analog_tv_mode()` and convenience wrappers `drm_mode_analog_ntsc_480i()` / `drm_mode_analog_pal_576i()`.
- Dependencies: DRM mode creation APIs, KUnit helpers for device/DRM setup, and `HZ_PER_KHZ` unit conversion.
- Integration role: ensures helper-generated timings match BT.601-derived expectations for hsync/htotal/vtotal and confirms wrapper helpers remain in sync with the generic builder.
- Risks: assertions are targeted to a few timing fields, so regressions in less-visible flags or metadata could pass unnoticed.
- Study note: comments explain the timing math behind line duration and make this file a good entry point for understanding how analog TV timings are derived in DRM.
