# Research: sources/elfutils/tests/run-low_high_pc.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-low_high_pc.sh`
Purpose: checks low/high PC extraction on a simple binary, the test binary itself, split DWARF executables, and the tool on itself.

Important symbols/configuration: `testrun ${abs_builddir}/low_high_pc -e ...`; includes `testrun_on_self ${abs_builddir}/low_high_pc -e`.

Dependencies/integration: depends on `low_high_pc`, split-DWARF fixtures, and harness helpers. It validates low/high PC handling across normal and split DWARF inputs.

Risks/study notes: this is broad smoke coverage with no expected stdout. Self-tests increase confidence that relocations and real build outputs work, not just canned fixtures.
