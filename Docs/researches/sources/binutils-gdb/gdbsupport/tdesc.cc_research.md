# Research: sources/binutils-gdb/gdbsupport/tdesc.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/tdesc.cc`
Purpose: implementation of target-description data model helpers, named-type lookup, feature/type/register construction, equality, and XML printing.

Key symbols: `tdesc_reg` ctor resolves `tdesc_type`; predefined type table `tdesc_predefined_types`; `tdesc_feature::accept` and `operator==`; creators `tdesc_create_reg/vector/struct/union/flags/enum`, mutators `tdesc_set_struct_size`, `tdesc_add_field`, `tdesc_add_typed_bitfield`, `tdesc_add_bitfield`, `tdesc_add_flag`, `tdesc_add_enum_value`; XML visitor `print_xml_feature::*`.

Dependencies/integration: depends on `tdesc.h`, `osabi`/architecture helpers declared elsewhere, `string_appendf`, `error`, visitor pattern.

Risks/study notes: target-defined and predefined types share one lookup namespace; XML output intentionally rejects builtin type emission directly and expects them to be referenced, not defined; equality compares deep contents but allows pointer identity shortcut.
