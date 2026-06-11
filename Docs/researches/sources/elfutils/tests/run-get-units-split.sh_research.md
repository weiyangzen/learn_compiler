# Research: sources/elfutils/tests/run-get-units-split.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-get-units-split.sh`
Purpose: validates split-unit discovery, especially skeleton CUs that link to split DWARF content.

Important symbols/configuration: plain `testrun` calls for broad coverage; `testrun_compare` blocks for `testfile-splitdwarf-4/5` and DWP overflow fixtures; key strings are `Got cudie unit_type: 4` and `Found a skeleton unit, with split die:`.

Dependencies/integration: depends on `get-units-split`, `test-subr.sh`, split DWARF fixtures, self-test helpers, and DWP package fixtures. Integration role is CU/unit-type and skeleton linkage coverage.

Risks/study notes: explicit comment says only two files actually contain skeleton units, so expected output is intentionally selective. Good place to study unit type 4 semantics and DWP index interaction.
