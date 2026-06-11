# Research: sources/binutils-gdb/gdb/f-lang.h

Source group: `group-000302-b150ebbeeefa`
Grouped report: `Docs/researches/groups/group-000302-b150ebbeeefa_research.md`

## `sources/binutils-gdb/gdb/f-lang.h`
- Purpose: declares the `f_language` implementation and shared Fortran support types/utilities.
- Important symbols: `f_language` overrides language identity, filename extensions, array ordering, case sensitivity, string/type/value printing, symbol lookup/completion, parser entry, and architecture/type registration; declares `common_block`, `builtin_f_type`, `builtin_f_type(gdbarch)`, `f77_get_upperbound`, `f77_get_lowerbound`, `calc_f77_array_dims`, `fortran_preserve_arg_pointer`, `fortran_adjust_dynamic_array_base_address_hack`.
- Dependencies: sits on top of `language.h`, `valprint.h`, and `char-print.h`; many method contracts are inherited from `language_defn`.
- Integration role: central public header for GDB’s Fortran language frontend. It defines the language object’s interface and exposes utilities consumed by printing, expression evaluation, and type/value helpers.
- Risks: several behavioral choices are encoded here and affect many subsystems, notably `case_sensitive_off`, `array_column_major`, and `range_checking_on_by_default`; `word_break_characters` mutates a cached copy of the base string to preserve `::` module separators, which is subtle but deliberate.
- Study notes: this header shows the user-facing semantic model GDB wants for Fortran: non-C array semantics, module-aware completion, character printing rules, and distinct builtin type families per architecture.
