# Research: sources/binutils-gdb/sim/testsuite/bfin/neg-3.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/neg-3.S`
- Purpose/integration: negation-of-zero flag regression.
- Key mechanics: verifies result `0`, checks that `AZ/AC0/AC0_COPY` are set, `AN/V/V_COPY` cleared, and unrelated `ASTAT` bits preserved.
- Risks/study notes: complements `neg-2.S`; together they bound the special cases for `NEG`.
