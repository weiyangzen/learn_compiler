# Research: sources/elfutils/tests/run-test-manyfuncs.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-test-manyfuncs.sh`
Purpose: runs `tests/test-manyfuncs` against `tests/manyfuncs.o`, a large-section/large-symbol-count object. Its value is delegating the real structural checks to the C binary and providing a stable shell entrypoint for the test suite. Study note: the 2025 copyright suggests this targets relatively recent regressions around extended indices.
