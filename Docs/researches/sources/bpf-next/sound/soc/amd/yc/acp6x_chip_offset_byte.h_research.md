# Research: sources/bpf-next/sound/soc/amd/yc/acp6x_chip_offset_byte.h

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/amd/yc/acp6x_chip_offset_byte.h`
Purpose: ACP 6.x absolute register map, including WOV and P1-specific blocks that the Yellow Carp driver actually uses. It is the hardware vocabulary behind `acp6x.h` and downstream code; study focus should be the WOV registers, ATU page-group coverage, and how this layout differs from the Van Gogh header. Risk is the same as any large macro map: silent breakage from stale or mistyped constants.
