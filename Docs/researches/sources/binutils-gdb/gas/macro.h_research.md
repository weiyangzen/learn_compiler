# Research: sources/binutils-gdb/gas/macro.h

Source group: `group-000211-0b5a76daeb49`
Grouped report: `Docs/researches/groups/group-000211-0b5a76daeb49_research.md`

## `sources/binutils-gdb/gas/macro.h`
- Purpose: public data model and API for macro processing.
- Important types: `enum formal_type` with optional/required/vararg; `formal_entry` stores formal name/default/actual plus index; negative indices `QUAL_INDEX`, `NARG_INDEX`, `LOCAL_INDEX` encode special MRI/local semantics. `macro_entry` holds body text, formals, formal hash, definition site, and invocation count.
- API surface: initialization/teardown (`macro_init`, `macro_end`), body capture (`buffer_and_nest`), definition/lookup/deletion (`define_macro`, `check_macro`, `delete_macro`), and `expand_irp`.
- Dependencies/integration: depends on `sb` and `htab_t`; shared by `read.c` and macro implementation. `macro_hash` and `macro_defined` are global integration points.
- Risks/study notes: `extern int macro_nest;` is declared here but not defined in the shown files, so expansion nesting is managed elsewhere. Consumers must understand the special negative formal indices.
