# Research: sources/elfutils/tests/run-dwfl-bug-offline-rel.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-dwfl-bug-offline-rel.sh`
- Purpose/integration: targeted regression for a historical offline related-debug-file issue. It runs `dwflmodtest -e testfile36` and expects to see the module first as raw ELF, then with separate DWARF from `testfile36.debug`.
- Risks/study notes: very narrow historical test. Strongly tied to output wording from the helper binary.
