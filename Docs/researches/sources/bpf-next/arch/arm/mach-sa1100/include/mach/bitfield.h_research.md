# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/bitfield.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/bitfield.h`
Generic bitfield encoding/extraction helper header used throughout old SA1100 register macros. `Fld`, `FSize`, `FShft`, `FMsk`, `FAlnMsk`, `FInsrt`, and `FExtr` are the core API; risk is silent overflow/UB if field sizes hit word width, but in this subset it is the foundational convention for nearly every register-builder macro.
