# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-de.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-de.h`
- Purpose: shared declarations for Display Engine, Frame Generator, and Timing Controller objects and APIs.
- Important symbols: `DC_DISPLAYS`, framegen limits, structs `dc_fg`, `dc_tc`, `dc_de`, and function prototypes for FG/TC operations.
- Dependencies: DRM mode definitions, regmap/clock/device headers.
- Integration role: common interface layer for the display-engine side of the DC pipeline.
- Risks: constants like `DC_FRAMEGEN_MAX_CLOCK_KHZ` constrain mode validation elsewhere.
- Study notes: FG and TC are modeled as separate structs but hang off each `dc_de`.
