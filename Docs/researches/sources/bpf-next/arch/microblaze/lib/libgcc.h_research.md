# Research: sources/bpf-next/arch/microblaze/lib/libgcc.h

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/lib/libgcc.h`
Shared header for the arch libgcc helpers. It defines `word_type`, endian-dependent `DWstruct`, `DWunion`, and helper prototypes; every 64-bit arithmetic helper depends on this layout being consistent with the selected byte order.
