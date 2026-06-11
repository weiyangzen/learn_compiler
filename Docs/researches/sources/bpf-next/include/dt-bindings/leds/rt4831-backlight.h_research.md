# Research: sources/bpf-next/include/dt-bindings/leds/rt4831-backlight.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/leds/rt4831-backlight.h`
Purpose: Richtek RT4831 backlight binding constants. Important symbols are over-voltage levels `RT4831_BLOVPLVL_*` and channel-enable bitmasks `RT4831_BLED_CH*EN` with `RT4831_BLED_ALLCHEN`. No includes. Risks/study notes: the channel macros are meant to be ORed, and `ALLCHEN` assumes exactly four backlight channels.
