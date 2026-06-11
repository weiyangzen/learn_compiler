# Research: sources/binutils-gdb/gas/testsuite/gas/cris/prefix.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/prefix.s`
Purpose: exhaustive CRIS prefix-instruction coverage for `bdap`, sized `bdap.{b,w,d}`, register/memory-indexed forms, `biap`, and `dip`, with many literal ranges and external symbols. It pairs each prefix with a following load/store to force prefix attachment. Risk/study: heavy on encoding/range boundary coverage; external symbols test relocation-capable prefix operands too.
