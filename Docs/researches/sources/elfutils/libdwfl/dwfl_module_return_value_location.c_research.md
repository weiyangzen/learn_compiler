# Research: sources/elfutils/libdwfl/dwfl_module_return_value_location.c

Source group: `group-004712-4dcf498ca214`
Grouped report: `Docs/researches/groups/group-004712-4dcf498ca214_research.md`

## `sources/elfutils/libdwfl/dwfl_module_return_value_location.c`
Delegates return-value location computation for a function type DIE to the EBL backend. It depends on `__libdwfl_module_getebl()` and `ebl_return_value_location()`, translating backend/libdw negative returns into libdwfl error codes. Integration role is ABI-specific call/return introspection; study note is the explicit split between weird-type, libdw, and libebl failures.
