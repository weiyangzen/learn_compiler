# Research: sources/bpf-next/drivers/leds/leds-hp6xx.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-hp6xx.c`
Purpose: board-specific LED driver for HP Jornada 6xx handhelds using direct port I/O. Important symbols are `hp6xxled_green_set()` and `hp6xxled_red_set()`, which flip active-low bits in `PKDR` and `HD64461_GPBDR`. Dependencies are architecture-specific I/O accessors and fixed LED classdev instances with predefined triggers. Integration role: very thin platform driver for legacy handheld hardware; risks are hardcoded global LED instances and complete dependence on arch-specific registers/macros.
