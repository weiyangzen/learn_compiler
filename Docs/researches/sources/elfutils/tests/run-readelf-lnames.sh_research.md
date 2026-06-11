# Research: sources/elfutils/tests/run-readelf-lnames.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-lnames.sh`
- Purpose: tests DWARF5 language metadata rendering, especially `DW_AT_language_name` and `DW_AT_language_version`, on mixed C++20 and C23 compilation units.
- Important mechanics: expected output shows legacy `language` enum values (`C_plus_plus_14`, `C11`) alongside newer `language_name` and `language_version` attributes that reveal the true source standards.
- Dependencies: `test-subr.sh`, `testfile-lnames`, `readelf`; comments document generation with experimental GCC 15.
- Integration role: ensures `readelf` prints newer language-identification attributes rather than relying solely on coarse legacy enums.
- Risks: tightly coupled to one compiler’s current emission strategy; if GCC updates the legacy enum it chooses, the fixture text must change even if elfutils is correct.
- Study notes: this fixture exists precisely because standard version can no longer be inferred from `DW_AT_language` alone.
