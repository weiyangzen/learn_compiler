# Research: sources/bpf-next/drivers/video/backlight/aat2870_bl.c

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/backlight/aat2870_bl.c`
- Simple platform backlight driver for the AAT2870 PMIC that writes brightness/current state through parent MFD callbacks.
- Core flow: `aat2870_brightness()` scales logical brightness to chip current range; `aat2870_bl_update_status()` writes `AAT2870_BLM` and enables/disables sink channels depending on zero/nonzero brightness transitions; probe requires `aat2870_bl_platform_data` and a matching `pdev->id == AAT2870_ID_BL`.
- Risks/study notes: platform-data-only driver with no DT path, minimal error recovery, and no `get_brightness()` implementation; it assumes the parent MFD exposes a synchronous `write()` op and leaves brightness state cached in software.
