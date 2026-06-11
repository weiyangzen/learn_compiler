# Research: sources/bpf-next/arch/microblaze/lib/Makefile

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/lib/Makefile`
Selects the arch lib implementation set: `memset`, optimized copy routines, old uaccess, and libgcc-style arithmetic helpers. Integration is straightforward build composition; config flips between C and assembly memcpy/memmove backends.
