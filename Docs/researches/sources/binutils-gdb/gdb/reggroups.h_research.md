# Research: sources/binutils-gdb/gdb/reggroups.h

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/reggroups.h`
- Purpose: declarations for register-group types and APIs.
- Important symbols:
  - `enum reggroup_type` distinguishes `USER_REGGROUP` from `INTERNAL_REGGROUP`.
  - `struct reggroup` is a small immutable name/type holder.
  - Exports default group singletons and APIs to allocate, add, list, find, and test default membership.
- Dependencies:
  - Minimal; relies on `std::vector` through returned references and `gdbarch` forward declaration.
- Integration role: public contract used by architectures, regcache snapshotting, and diagnostics.
- Risks:
  - `reggroup` does not own its name; caller lifetime matters unless allocated via gdbarch obstack helper.
- Study notes: combine with `reggroups.c` to understand group storage and default semantics.
