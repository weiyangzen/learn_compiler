# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-2-bad.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-2-bad.s`
Negative SME2.1 test for strided `luti2`/`luti4`. It rejects illegal strided tuple layouts, wrong element widths, missing `zt0`, out-of-range lane indices, bad tuple strides, and malformed source tuple syntax. Study note: these “bad” cases are the best guide to the specific strided-register patterns accepted by the SME2.1 lookup instructions.
