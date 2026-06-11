# Research: sources/bpf-next/arch/sparc/lib/libgcc.h

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/libgcc.h`
Small support header for libgcc-style multiword arithmetic. It defines `word_type`, `DWstruct`, and `DWunion` for splitting/joining `long long` values, and includes `asm/byteorder.h`. Integration role is ABI/representation glue for libgcc helper code in this directory.
