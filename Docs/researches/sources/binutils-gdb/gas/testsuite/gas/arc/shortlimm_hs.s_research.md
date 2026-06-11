# Research: sources/binutils-gdb/gas/testsuite/gas/arc/shortlimm_hs.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/shortlimm_hs.s`
Purpose: short-limm encoding acceptance on HS with more operand permutations. Important symbols/config: `.cpu HS`, `add_s`, `cmp_s`, `mov_s`, conditional `mov_s.ne`. Dependencies: HS short-literal support and operand flexibility. Integration role: ensures HS backend supports broader short-limm forms than older cores. Risks/study: values `0x1000/0x1001` probe boundary handling.
