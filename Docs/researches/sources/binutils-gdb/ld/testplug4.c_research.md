# Research: sources/binutils-gdb/ld/testplug4.c

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testplug4.c`
Test plugin for `get_input_file`, `get_view`, `release_input_file`, and `get_symbols` using a richer symbol set (`def`, `weakdef`, `undef`, `common`) on `pr20070b.c`/`libpr20070.a`. It depends on `tv_get_symbols_v2` and GNU property/view fixtures. Integration role is checking symbol-resolution classification end to end. Main study point is the mapping between plugin-side symbol kinds and linker-computed `LDPR_*` outcomes.
