# Research: sources/binutils-gdb/ld/testsuite/ld-alpha/tlsbin.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlsbin.s`
Alpha executable-side TLS access matrix. `_start` uses `rduniq`, IE accesses to global and exec-local symbols, LE accesses via `!tprel`, `!tprelhi/lo`, and another IE-like load. Integration role is end-to-end TLS relocation behavior in a final executable. Study note: pairs with `tlsbinpic.s` and `tlslib.s`.
