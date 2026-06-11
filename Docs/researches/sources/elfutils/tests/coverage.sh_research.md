# Research: sources/elfutils/tests/coverage.sh

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/coverage.sh`
Purpose: post-build coverage summarizer for elfutils subdirectories using `.gcno/.gcda` files and `gcov`. Important symbols/config: optional `-v`, per-directory loop, `gawk` parsing of `gcov` output, and “unused file” reporting when `.gcda` is absent. Dependencies/integration: bash, `gcov`, `gawk`, build-tree layout one level up; risk is brittle text parsing and assumptions about source extensions being only `.c` or `.cxx`. Study note: this is build/test tooling, not library logic.
