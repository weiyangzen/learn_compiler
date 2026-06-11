# Research: sources/bpf-next/include/linux/units.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/units.h`
Purpose: shared unit/scaling constants and temperature conversion helpers. Important symbols include SI prefixes, percentage-scale macros, frequency/power/energy byte-rate conversions, `ABSOLUTE_ZERO_MILLICELSIUS`, and helpers converting between Kelvin/Celsius representations at milli/deci granularity. Dependencies are `bits.h` and `math.h` for `BITS_PER_BYTE` and `DIV_ROUND_CLOSEST`. Risk/study note: some metric-prefix macros are for denominators (`DECI`, `CENTI`, `MILLI`, etc.) rather than multipliers in the usual human sense, so call sites need semantic care.
