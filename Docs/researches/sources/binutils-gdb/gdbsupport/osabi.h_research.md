# Research: sources/binutils-gdb/gdbsupport/osabi.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/osabi.h`
Purpose: public declaration of the `gdb_osabi` enum and name/lookup helpers.

Key symbols: enum `gdb_osabi` generated from `osabi.def`; declarations for `osabi_from_tdesc_string`, `gdbarch_osabi_name`, `osabi_triplet_regexp`.

Dependencies/integration: shared by GDB and gdbserver target-description handling.

Risks/study notes: header comment warns enum edits must stay in sync with `osabi.cc`’s lookup table.
