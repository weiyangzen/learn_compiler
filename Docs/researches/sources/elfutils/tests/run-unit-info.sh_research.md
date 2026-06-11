# Research: sources/elfutils/tests/run-unit-info.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-unit-info.sh`
Purpose: exercises `unit-info` against a wide DWARF corpus: debug-types, DWZ multi-file, PPC64 debuginfo, DWARF4/5, split DWARF, DWO, and self-tests. Important assertions are the long golden outputs for split DWARF4/5 unit metadata and the `testrun_on_self_exe/lib` smoke coverage. Integration role is broad regression coverage for `dwarf_get_units` and `dwarf_cu_info`; risk is large dependence on exact DIE tags and unit-type metadata in baked fixtures.
