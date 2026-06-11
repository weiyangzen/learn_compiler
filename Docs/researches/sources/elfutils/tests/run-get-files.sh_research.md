# Research: sources/elfutils/tests/run-get-files.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-get-files.sh`
Purpose: exercises file-table extraction from DWARF line programs across classic DWARF, split DWARF (`.dwo`), DWP packages, and a custom `DW_LNE_define_file` case.

Important symbols/configuration: repeated `testrun_compare ${abs_builddir}/get-files ...`; custom tempfiles `files`, `define-files.out`, `get-files-define-file.out`; `testfile-define-file` comment explains manual line-program editing.

Dependencies/integration: depends on `get-files`, many prebuilt fixtures, shell tools `cat`/`echo`, and `test-subr.sh`. It covers file/directory tables across DWARF v4/v5, skeleton/split units, and package indexes.

Risks/study notes: many outputs encode format differences, especially DWARF5 where `file[0]` becomes the main source instead of `"???"`. The define-file tail is a targeted regression for extended line opcodes and dynamic file table growth.
