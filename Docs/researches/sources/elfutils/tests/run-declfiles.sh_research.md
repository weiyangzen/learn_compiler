# Research: sources/elfutils/tests/run-declfiles.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-declfiles.sh`
- Purpose/integration: large golden-output test for `declfiles` across DWARF 4, DWARF 5, split DWARF (`.dwo`), and packaged DWARF (`.dwp`). It validates declaration-site reporting, nesting, CU separation, and path attribution using fixed prerecorded corpora.
- Risks/study notes: extremely exacting about traversal order and printed source paths, so updates to producer output or traversal logic will churn expectations. The file is valuable as semantic coverage for declaration graph walking, especially split-DWARF/DWP handling.
