# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/dv-safe.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/dv-safe.s`
Tests `.pred.safe_across_calls` declarations using ranges and comma lists, then checks predicated writes around a `br.call.sptk`. Label `L` is the call target; the important behavior is that selected predicates remain safe across calls for DV analysis purposes. Risk is limited to predicate metadata handling.
