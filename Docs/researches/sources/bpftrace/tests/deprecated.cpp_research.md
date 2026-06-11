# Research: sources/bpftrace/tests/deprecated.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/deprecated.cpp`
- Purpose: verifies deprecated-syntax diagnostics from `CreateDeprecatedPass()`.
- Key symbols: single regression for `sarg0`, expecting deletion guidance mentioning version history.
- Integration/risk/study notes: tiny but user-facing; diagnostic wording is part of the compatibility message contract.
