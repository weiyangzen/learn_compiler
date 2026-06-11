# Research: sources/binutils-gdb/include/som/internal.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/som/internal.h`
- Purpose: internal host-native SOM structure definitions for BFD.
- Important symbols: native-endian `som_clock`, `som_header`, `som_aux_id`, `som_string_auxhdr`, compilation-unit/exec/space/subspace/LST header structs, often using C bitfields for decoded semantics.
- Integration role: in-memory representation after BFD decodes external SOM byte streams from headers like `som/aout.h` and `som/lst.h`.
- Risks/study notes: unlike external headers, these use host C bitfields, so they are not portable wire formats; code must never cast file bytes directly to these structs.
