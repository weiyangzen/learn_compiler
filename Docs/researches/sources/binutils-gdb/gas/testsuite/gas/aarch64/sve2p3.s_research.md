# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p3.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p3.s`
Positive SVE2.3 coverage for pairwise arithmetic (`addqp`, `addsubp`, `subp`), narrowing converts (`fcvtzsn`, `fcvtzun`), `luti6`, widened accumulate ops (`sabal`, `uabal`), nonpredicated scalar-convert forms, `sdot/udot` extensions, and narrowing shifts. Important configuration is the late `.arch armv8-a+sve2p3` switch for byte-form `luti6`, showing feature-gated syntax within one file.
