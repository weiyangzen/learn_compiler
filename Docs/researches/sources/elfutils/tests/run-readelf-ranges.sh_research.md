# Research: sources/elfutils/tests/run-readelf-ranges.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-ranges.sh`
- Purpose: focused regression suite for `readelf --debug-dump=ranges` over classic `.debug_ranges`, DWARF5 `.debug_rnglists`, and split DWARF skeleton usage.
- Important mechanics: mirrors the location-list style matrix with processed output, `-N`, `-U`, DWARF4 vs DWARF5 comparison, and split-dwarf `rnglists_base` behavior validated both via ranges output and an `info` dump of the skeleton CU attributes.
- Dependencies: `test-subr.sh`, `testfileloc`, `testfile-dwarf-4/5`, splitdwarf fixtures, `readelf`.
- Integration role: isolates range-list decoding from location-list complexity and specifically checks skeleton/DWO offset-table linkage in DWARF5 and older GNU split-dwarf.
- Risks: still offset- and fixture-sensitive; because expected output is textual, any formatting normalization change will break the test even if data interpretation is still correct.
- Study notes: the explicit `info` verification near the end is important context: it proves the second split DWARF CU’s `rnglists_base` is what makes the preceding range-list offsets meaningful.
