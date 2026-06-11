# Research: sources/bcc/tests/cc/test_zip.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_zip.cc`
- Purpose: tests zip archive support used by debuginfo/module resolution.
- Important symbols/config: `bcc_zip_archive_open`, `bcc_zip_archive_find_entry`, `bcc_zip_archive_find_entry_at_offset`, `bcc_zip_archive_open_and_find`; helpers validate entry names and uncompressed contents.
- Dependencies: `bcc_zip.h`, Catch2, archive fixtures in `CMAKE_CURRENT_BINARY_DIR`.
- Integration role: confirms both name-based and offset-based lookup, plus `archive.zip!/path` compound-path handling.
- Risks/study notes: assertions assume stored entries are uncompressed (`compression == 0`); compressed-entry behavior is not covered.
