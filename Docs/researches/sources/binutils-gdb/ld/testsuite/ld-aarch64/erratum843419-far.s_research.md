# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum843419-far.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum843419-far.s`
Range-focused erratum 843419 fixture. `_start` is aligned to a page boundary, then uses `adrp x0, _start + 0x80000000` before a memory access sequence that should trigger or avoid workaround behavior depending on distance. Study note: “far” here refers to the ADPR page span.
