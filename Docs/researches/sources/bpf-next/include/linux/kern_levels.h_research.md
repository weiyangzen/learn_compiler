# Research: sources/bpf-next/include/linux/kern_levels.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kern_levels.h`
- Purpose: defines printk loglevel string prefixes and their integer equivalents.
- Important symbols: `KERN_EMERG` through `KERN_DEBUG`, `KERN_CONT`, `KERN_DEFAULT`, `LOGLEVEL_*`.
- Dependencies: none beyond basic preprocessing.
- Integration role: common logging ABI between callers and printk parsing.
- Risks: `KERN_CONT` is documented as early-boot/core-only because continuation lines are not SMP-safe in general.
- Study notes: the string form embeds ASCII SOH + level, which printk parses out of message text.
