# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/rvalue-ref-params.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/rvalue-ref-params.cc`
Purpose: rvalue-reference analog of `ref-params.cc`. It covers base/derived binding through `std::move`, multiple inheritance via `MultiChild`, primitive rvalue refs in `f3`/`f4`, and globals `global_int`/`global_float` explicitly noted as GDB-visible; dependency is `<utility>`. Risk is mainly optimizer elision of temporaries, so the direct calls and breakpoints matter.
