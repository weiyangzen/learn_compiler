# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin32.td

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin32.td`
Expectation file for `tlssunbin32.s`. It inspects `.tdata` contents after linking with `libtlslib32.so` and a PIC object, effectively validating TLS segment layout and merged data placement. Integration is output-data verification, not execution. Study note: the regex spans multiple offsets because the TLS image includes both executable and shared-library contributions.
