# Research: sources/elfutils/tests/run-compress-test.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-compress-test.sh`
Purpose: exercises `elfcompress` conversions among uncompressed, GNU `.zdebug`, gABI zlib, and optionally zstd forms, then validates with `elflint`, `elfcmp`, size checks, and `readelf` header probes. Important symbols are `testrun_elfcompress_file()` and `testrun_elfcompress()`, which also pass merged-string-table variants through `${abs_top_builddir}/tests/elfstrmerge`. Integration role is end-to-end section compression format compatibility across ELF32/64 and endianness. Risks: expensive runtime, disabled under valgrind, depends on `stat -c%s`, optional `ELFUTILS_ZSTD`, and exact section-name/header conventions.
