# Research: sources/bcc/tests/CMakeLists.txt

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/tests/CMakeLists.txt`
- Purpose: top-level test registration for the BCC test tree.
- Important symbols/configuration: generates `wrapper.sh` from `wrapper.sh.in`; always registers `style-check`; conditionally adds `cc`, `python`, and `lua` test subdirectories only when `ENABLE_CLANG_JIT` is enabled.
- Dependencies: CMake test infrastructure and the shell style-check script.
- Integration role: gates language-specific tests behind the JIT/clang build option and centralizes the wrapper path in `TEST_WRAPPER`.
- Risks: when `ENABLE_CLANG_JIT` is off, most tests in this tree are skipped by configuration rather than runtime, which can hide regressions in packaging-only builds.
- Study notes: `PASS_REGULAR_EXPRESSION ".*"` effectively treats any output as acceptable for the style-check test, leaving exit status as the main signal.
