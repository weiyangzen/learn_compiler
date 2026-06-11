# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ie-le-2.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ie-le-2.s`
Non-consecutive IE-to-LE relaxation test. It separates `mrs`, `adrp`, `ldr`, `add`, and final load with `nop`s. Integration role is proving that relaxation recognizers are not tied to contiguous instruction sequences. Study note: good pattern-matching stress case.
