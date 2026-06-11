# Research: sources/binutils-gdb/gold/testsuite/script_test_9.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_9.sh`
- Purpose: checks `.init` and `.text` land in the same RX segment and `.data` in a separate RW segment.
- Deps/role: matches `LOAD` permissions and section-to-segment mapping indices. Risk/study: depends on readelf-like “00/01” mapping numbering.
