# Research: sources/bpf-next/include/video/sh_mobile_lcdc.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/sh_mobile_lcdc.h`
Configuration and register-definition header for Renesas SH Mobile LCDC, mixing hardware constants with platform-facing config structs for channels, panels, overlays, backlight, and SYS-bus transport. Important symbols are interface enums (`RGB*`, `SYS*`), polarity flags, and `struct sh_mobile_lcdc_info`; study focus should be how board data selects panel wiring and transfer callbacks, because the risk surface is mostly incorrect platform configuration rather than algorithmic code.
