# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/mipi-csis.h

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/mipi-csis.h`
- Purpose: minimal public constants for the MIPI-CSIS driver.
- Important symbols: driver/subdev names, entity count, lane limits, pad indices/count, default frame size.
- Dependencies/config: shared by `mipi-csis.c` and media-device glue.
- Integration role: provides stable identifiers and topology constants used when registering and linking CSIS entities.
- Risks: fixed `CSIS_MAX_ENTITIES` and per-instance lane caps are compile-time assumptions for supported SoCs.
- Study notes: only two pads exist, so CSIS is modeled as a pure sink-to-source bridge without local crop/compose state.
