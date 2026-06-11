# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/data-loc.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/data-loc.c`
Purpose: classic “fat pointer” storage model for dynamic-array decoding tests. Two tables expose separate data and bounds arrays, bundled through `struct fat_pointer`.
Important symbols/configuration: `table_1`, `table_2`, each with `*_data` and `*_bounds`; `main` mutates upper bounds to `2` and `3`. Dependencies/integration: external DWARF describes how to transform these raw pointers into arrays for GDB pretty/value printing. Risks/study notes: runtime bound mutation means tests can verify live bound reading, not just static initialization.
