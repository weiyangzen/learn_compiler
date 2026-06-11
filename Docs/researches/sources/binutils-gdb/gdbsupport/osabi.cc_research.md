# Research: sources/binutils-gdb/gdbsupport/osabi.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/osabi.cc`
Purpose: runtime mapping between `gdb_osabi` enum values, human-readable names, and target-triplet regex strings.

Key symbols: `gdb_osabi_names[]` is generated from `osabi.def`; `gdbarch_osabi_name`, `osabi_from_tdesc_string`, `osabi_triplet_regexp`.

Dependencies/integration: depends on `gdbsupport/osabi.h`, `ARRAY_SIZE`, and `streq`; index order must match enum order exactly.

Risks/study notes: invalid enum values fall back to the `<invalid>` entry; ABI compatibility depends on keeping emitted strings stable, especially for gdbserver/tdesc interchange.
