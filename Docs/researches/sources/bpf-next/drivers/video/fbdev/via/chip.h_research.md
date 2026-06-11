# Research: sources/bpf-next/drivers/video/fbdev/via/chip.h

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/chip.h`
- Purpose: Central chip, transmitter, LVDS, and settings type definitions for the VIA framebuffer stack.
- Important symbols/configuration: `UNICHROME_*` chip IDs and PCI DIDs; `enum via_2d_engine`; TMDS/LVDS transmitter IDs and I2C addresses; `struct chip_information`, `struct tmds_chip_information`, `struct lvds_chip_information`, and display-setting structs.
- Dependencies: Pulled in by the VIA umbrella headers and used throughout detection/modesetting/output routing code.
- Integration role: Provides the driver’s internal “hardware inventory” schema: what chip is present, what 2D engine it has, and what external/internal panel transmitters exist.
- Risks: Most fields are plain ints/macros rather than stronger enums/flags; a wrong `gfx_chip_name` cascades into many wrong switch branches elsewhere.
- Study notes: `chip_information` is the top-level per-device descriptor that later files populate and consult.
