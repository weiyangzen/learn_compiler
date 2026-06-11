# Research: sources/elfutils/tests/run-readelf-dwz-multi.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-dwz-multi.sh`
- Purpose: regression test for `readelf --debug-dump=info` against DWZ multi-file alternate debug info, including both a main executable/shared object pair and a string-heavy `.multi` case.
- Important mechanics: stages `testfile_multi.dwz` once beside the binary and once under `.dwz/`, then compares exact `readelf` output showing `GNU_strp_alt` and `GNU_ref_alt` resolution from alternate debug data. A second fixture checks alternate-string usage in `testfile-dwzstr`.
- Dependencies: `test-subr.sh`, `testfiles`, `testrun_compare`, `${abs_top_builddir}/src/readelf`; fixtures are prebuilt from the commented GCC/DWZ commands.
- Integration role: validates that elfutils locates DWZ companion files in both standard locations and correctly renders imported units, alternate references, and alt-string-backed attributes for executables and DSOs.
- Risks: highly brittle to fixture regeneration because expected output hardcodes section numbers, CU offsets, compiler producer strings, absolute source paths, and symbol addresses; it is only stable if the shipped binaries stay unchanged.
- Study notes: this is a good map of DWZ-specific DWARF forms actually exercised by `readelf`: `imported_unit`, `GNU_ref_alt`, `GNU_strp_alt`, and fallback lookup in `.dwz/`.
