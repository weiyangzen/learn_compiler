# Research: sources/elfutils/tests/run-attr-integrate-skel.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-attr-integrate-skel.sh`
Purpose: tests split-DWARF skeleton/split-unit attribute integration for DWARF v4 and v5. It feeds `testfile-splitdwarf-{4,5}` into `${abs_builddir}/attr-integrate-skel` and checks specific merged values like `addr_base`, `low_pc`, and whether skeleton units use `high_pc` or `ranges`. Integration role is DWARF consumer correctness when reading `.dwo`-backed compilation units. Risk: expected offsets are fixture-specific and tightly coupled to producer/layout details.
