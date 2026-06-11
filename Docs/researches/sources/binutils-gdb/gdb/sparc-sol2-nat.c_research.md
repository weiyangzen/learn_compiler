# Research: sources/binutils-gdb/gdb/sparc-sol2-nat.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-sol2-nat.c`
Solaris SPARC native `/proc` glue. It conditionally aliases 32-bit vs 64-bit supply/collect helpers and greg/fpreg maps based on `PR_MODEL_NATIVE`, then exports `supply_*`/`fill_*` functions consumed by the generic procfs layer. Integration role is thin build-time selection logic; risk is explicit in comments: a 32-bit GDB cannot debug a 64-bit Solaris target through this path.
