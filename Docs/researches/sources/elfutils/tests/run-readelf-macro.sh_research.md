# Research: sources/elfutils/tests/run-readelf-macro.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-macro.sh`
- Purpose: checks `readelf --debug-dump=macro` on both GCC-style DWARF4 macro info and Clang-style DWARF5 macro info.
- Important mechanics: first fixture validates include chains plus a large indirect builtin-macro table and user macros from `common.h`; second fixture validates DWARF5 `strx`-backed macro strings, inline user macros, and Clang’s very large predefined macro set.
- Dependencies: `test-subr.sh`, `testfilemacro`, `testfileclangmacro`, `readelf`.
- Integration role: ensures elfutils can parse both old and new macro sections, including include nesting, file stack transitions, indirect strings, and producer-specific builtin macro inventories.
- Risks: enormous expected outputs are inherently brittle and expensive to review; many lines are compiler-version fingerprints rather than elfutils-specific behavior.
- Study notes: the most important signal is structural: offset headers, `start_file`/`end_file`, include-offset references, and macro string form (`indirect` vs `strx`).
