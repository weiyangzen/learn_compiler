# Research: sources/binutils-gdb/opcodes/ia64-war.tbl

Source group: `group-000552-1ce4feaf70bd`
Grouped report: `Docs/researches/groups/group-000552-1ce4feaf70bd_research.md`

## `sources/binutils-gdb/opcodes/ia64-war.tbl`
- Purpose: minimal WAR dependency table for IA-64, currently a single rule.
- Important symbols/config:
  - Only row: resource `PR63`, readers `IC:pr-readers-br+1`, writers `IC:mod-sched-brs`, semantics `stop`.
- Dependencies:
  - Same tabular ecosystem and `IC:` vocabulary as the other IA-64 dependency tables.
- Integration role:
  - Captures a specific write-after-read hazard around predicate register 63 and modulo-scheduled branches.
- Risks:
  - Because it is tiny, missing rules would be easy to overlook; correctness depends on other tables covering the rest of the matrix.
- Study notes:
  - This file is a special-case supplement, not a comprehensive dependency description.
