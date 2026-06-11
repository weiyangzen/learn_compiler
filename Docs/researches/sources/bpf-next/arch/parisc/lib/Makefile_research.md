# Research: sources/bpf-next/arch/parisc/lib/Makefile

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/lib/Makefile`
- Purpose: build manifest for PA-RISC arch library code, separating always-linked library objects from regular built-in objects.
- Important symbols/config: `lib-y := lusercopy.o bitops.o io.o memset.o memcpy.o ucmpdi2.o delay.o` and `obj-y := iomap.o`. Study notes: `lib-y` members provide common low-level routines used across the architecture; `iomap.o` is built in but not part of the lib archive.
