# Research: sources/binutils-gdb/sim/testsuite/bfin/random_0030.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/random_0030.S`
- Purpose/integration: `(M, T)` regression suite focused on truncate-mode behavior.
- Key mechanics: many add/sub MAC cases compare accumulator/register outputs and exact flags under the `T` modifier.
- Risks/study notes: complements `S2RND` and `TFU` suites by checking truncation rather than rounding.
