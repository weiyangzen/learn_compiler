# Research: sources/elfutils/tests/run-macro-test.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-macro-test.sh`
Purpose: verifies that `readelf --debug-dump=info` reports the correct macro attribute kind for DWARF4 macro encodings.

Important symbols/configuration: checks `macro_info` for `testfile-macinfo` and `GNU_macros` for `testfile-macros`; uses a shared tempfile `readelf.macros.out` and manual `status` accumulation.

Dependencies/integration: depends on `src/readelf`, grep, and two macro-enabled fixtures built with different GCC flags. Integration role is coverage for `.debug_macinfo` vs GNU macro tables.

Risks/study notes: narrow textual regression only. The distinction between strict DWARF and GNU extensions is the whole point.
