# Research: sources/binutils-gdb/sim/testsuite/bfin/neg-2.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/neg-2.S`
- Purpose/integration: negation overflow test for `-0x80000000`.
- Key mechanics: captures pre/post `ASTAT`, verifies result remains `0x80000000`, checks cleared bits (`AZ/AC0/AC0_COPY`), set bits (`AN/V/V_COPY/VS`), and unaffected bits from the incoming state.
- Risks/study notes: strong template for flag-preservation testing; especially valuable because this case should overflow without changing magnitude.
