# Research: sources/binutils-gdb/gdbsupport/tdesc.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/tdesc.h`
Purpose: public target-description model and visitor API for registers, types, features, and target descriptors.

Key symbols: visitor `tdesc_element_visitor`; base `tdesc_element`; data types `tdesc_reg`, `tdesc_type`, `tdesc_type_builtin`, `tdesc_type_vector`, `tdesc_type_with_fields`, `tdesc_feature`; creation/query functions for target descs, architecture, osabi, compatible entries, types, fields, and XML output; smart-pointer aliases for `target_desc`.

Dependencies/integration: shared contract between GDB/gdbserver/common tdesc generation and consumption; uses `osabi.h` and many ownership-bearing `std::unique_ptr` aliases.

Risks/study notes: actual `target_desc` implementation is opaque and has distinct deleter implementations in GDB vs gdbserver; field encoding overuses `start/end` for both bitfield positions and enum values, which is compact but semantically mixed.
