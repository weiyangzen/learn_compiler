# Research: sources/binutils-gdb/include/som/aout.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/som/aout.h`
- Purpose: external SOM a.out binary layout definitions for BFD.
- Important symbols: `som_external_header`, aux-header structs, space/subspace/symbol record structs, magic/version constants, and many bit-mask macros for packed flag fields.
- Integration role: describes on-disk big-endian SOM records as byte arrays, suitable for host-independent parsing/serialization.
- Dependencies: includes `clock.h` for embedded timestamp layout.
- Risks/study notes: comments note SOM bitfield conventions and HPPA big-endianness, but these external structs avoid C bitfields entirely; field extraction requires manual endian/bit-mask logic elsewhere; typo `SOM_SYMBOL_XLEAT_MASK` likely intends `XLEAST`.
