# Research: sources/elfutils/tests/run-early-offscn.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-early-offscn.sh`
- Purpose/integration: minimal smoke test for `early-offscn` on one ELF and one offset (`0x500`). It exists to keep early section lookup logic from regressing at all.
- Risks/study notes: exit-code only and very narrow. Useful as a low-cost guard, not deep functional coverage.
