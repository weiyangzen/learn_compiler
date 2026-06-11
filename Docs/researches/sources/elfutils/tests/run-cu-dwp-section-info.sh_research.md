# Research: sources/elfutils/tests/run-cu-dwp-section-info.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-cu-dwp-section-info.sh`
Purpose: validates `${abs_builddir}/cu-dwp-section-info` output for DWARF package files (`.dwp`) in DWARF 4, DWARF 4 strict, and DWARF 5 forms. It checks per-CU/TU section contribution offsets and sizes for INFO, TYPES, ABBREV, LINE, LOCLISTS, STR_OFFSETS, MACRO, and RNGLISTS. Integration role is DWP index/section-contribution decoding correctness. Risks: highly fixture-specific hex offsets and mixed CU/TU cases make updates delicate.
