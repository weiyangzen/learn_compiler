# Research: sources/binutils-gdb/gdb/guile/scm-type.c

Source group: `group-000315-dfe5c5076686`
Grouped report: `Docs/researches/groups/group-000315-dfe5c5076686_research.md`

## `sources/binutils-gdb/gdb/guile/scm-type.c`
- Purpose: exposes GDB types and fields to Scheme, including lookup, qualification changes, derived pointer/reference/array/vector types, composite field access, and type equality.
- Important symbols: `type_smob` is eqable and either objfile-backed or globally uniqued; `field_smob` carries a containing type SCM plus field index; `tyscm_deleter` preserves objfile-owned types by deep-copying them before objfile teardown; `%type-next-field!` drives field iterators.
- Dependencies/integration: integrates with GDB type constructors (`lookup_pointer_type`, `lookup_array_range_type`, `make_cv_type`, `copy_type_recursive`), language/type printers, and the generic iterator framework.
- Risks: this file preserves type usability after objfile deletion by copying types, so type smobs do not follow the simpler “invalidate on free” model used by symbols/symtabs. A visible mismatch exists in `field-bitsize`: it returns `field->loc_bitpos()` rather than an obvious bitsize accessor, which is worth verifying against GDB’s field model.
- Study notes: `tyscm_get_composite` strips typedefs and pointer/reference layers before requiring struct/union/enum; `type-field` and `type-has-field?` only search direct fields, not inherited/base fields; `type-range` falls back to zeroes for non-constant bounds.
