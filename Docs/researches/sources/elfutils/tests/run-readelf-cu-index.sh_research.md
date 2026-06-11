# Research: sources/elfutils/tests/run-readelf-cu-index.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-readelf-cu-index.sh`
Purpose: validates `readelf --debug-dump=cu_index` on DWP package index sections for DWARF4 and DWARF5.

Important symbols/configuration: fixtures `testfile-dwp-4.dwp`, `testfile-dwp-5.dwp`; expected output prints `.debug_cu_index` and `.debug_tu_index` metadata, slots, offset tables, and size tables.

Dependencies/integration: depends on `src/readelf` and DWP fixtures. Integration role is package-index decoding, including version-specific column layouts.

Risks/study notes: marked Copyright 2026, suggesting relatively new coverage. Particularly useful for studying DWP hash-slot tables and v4/v5 column differences (`rngs` column added in v5).
