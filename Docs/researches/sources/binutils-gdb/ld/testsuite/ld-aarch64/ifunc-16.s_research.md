# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-16.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-16.s`
More complex IFUNC aliasing test. `fct` is a global IFUNC aliased to `resolve`, hidden `int_fct` aliases `fct`, `resolve` calls unresolved `ifunc`, and `g` calls `int_fct`. Integration role is exercising nested alias, hidden alias, and IFUNC call resolution. Risk/study: several layers of `.set` make symbol semantics subtle.
