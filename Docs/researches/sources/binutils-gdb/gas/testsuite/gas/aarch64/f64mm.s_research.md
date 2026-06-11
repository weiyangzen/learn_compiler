# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/f64mm.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/f64mm.s`
Positive SVE coverage combining `fmmla` on `.d` lanes, LD1RO* broadcast loads with indexed/immediate addressing, and `zip/uzp/trn` on `.q`. Integration role spans both new matrix instructions and related SVE2.1ish lane/load features; study note: this file mixes several feature clusters rather than staying single-purpose.
