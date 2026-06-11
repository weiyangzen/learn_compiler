# Research: sources/elfutils/tests/run-varlocs-vars.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-varlocs-vars.sh`
Purpose: targeted regression test for variable location expression formatting across compiler (`gcc`/`clang`), DWARF version (4/5), and word size (32/64) combinations. Important assertions are the exact `exprloc` lines, especially the DWARF5 formatting difference (`addr:` vs `addr(...)`) for clang; it depends on `grep exprloc` filtering the helper output. Risk: one invocation for `clang-dwarf5-64` appears to rerun the 32-bit file, so coverage may be accidentally duplicated rather than truly 64-bit there.
