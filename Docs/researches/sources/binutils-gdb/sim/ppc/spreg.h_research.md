# Research: sources/binutils-gdb/sim/ppc/spreg.h

Source group: `group-000640-94977860359f`
Grouped report: `Docs/researches/groups/group-000640-94977860359f_research.md`

## `sources/binutils-gdb/sim/ppc/spreg.h`
Generated enum of known SPR numbers plus accessor prototypes. It is ABI-relevant because many structures store SPRs in flat arrays indexed by these numeric constants, and `nr_of_sprs = 1024` fixes the size of that storage.
