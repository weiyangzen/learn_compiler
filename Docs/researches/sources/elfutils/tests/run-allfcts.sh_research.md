# Research: sources/elfutils/tests/run-allfcts.sh

Source group: `group-004724-1dc3e5df8b4b`
Grouped report: `Docs/researches/groups/group-004724-1dc3e5df8b4b_research.md`

## `sources/elfutils/tests/run-allfcts.sh`
- Purpose: core regression suite for `allfcts`, verifying enumeration of functions from DWARF across ordinary binaries, nested functions, C++ methods, LTO outputs, and DWARF5 line tables.
- Important symbols/configuration: runs `${abs_builddir}/allfcts` over several fixture groups. Comments describe the source programs used to build nested-function, class-method, and LTO samples.
- Coverage visible here: baseline function listing with source line numbers, GNU C nested functions, C++ member functions, duplicate/varied ordering from different GCC LTO versions, and DWARF5 `.debug_line` file-table index 0 handling.
- Dependencies/integration role: integration test for libdw function DIE scanning plus source/line attribution across multiple producer styles and optimization/LTO transformations.
- Risks/study notes: expected outputs show compiler-version-specific behavior, especially for LTO where ordering/duplication differs across GCC 8/9/10. This script is a compact guide to real producer quirks that elfutils intentionally tolerates rather than normalizes.
