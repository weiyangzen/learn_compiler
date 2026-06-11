# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlspie64.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlspie64.s`
64-bit SPARC PIE TLS version of the previous file. It uses `ldx` where pointer-sized accesses are required but otherwise exercises the same GD/LD/IE transition coverage. Integration and risks are the same. Study note: this is the 64-bit relaxation reference case.
