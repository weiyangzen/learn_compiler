# Research: sources/elfutils/tests/run-readelf-multi-noline.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-multi-noline.sh`
- Purpose: checks line-table dumping when a multi-CU executable contains some compile units with `.debug_line` tables but no actual line statements.
- Important mechanics: first two tables (`a.c`, `b.c`) are expected to print `No line number statements.`; the third (`m.c`) still decodes normally in both raw and decoded modes.
- Dependencies: `test-subr.sh`, `testfile_multi_noline`, `readelf`.
- Integration role: guards formatting and control flow in `readelf` so empty tables are reported cleanly without breaking later CU decoding.
- Risks: narrow scenario, but a useful edge case because empty tables can trigger iterator bugs or awkward decoded output.
- Study notes: the decoded-line output intentionally emits CU headers for empty units with no row entries, which is the behavior being locked in.
