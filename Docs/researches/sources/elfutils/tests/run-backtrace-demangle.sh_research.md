# Research: sources/elfutils/tests/run-backtrace-demangle.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-demangle.sh`
Purpose: verifies `stack` output from a C++ core includes demangled symbols and frame limiting behavior. Key checks: respects `ELFUTILS_DISABLE_DEMANGLE`, disables valgrind during dump, expects exit code `1` with “shown max number of frames”, and greps for `f` and `cxxfunc(int)`. Integration role is user-facing symbol presentation from unwind stacks. Risks: depends on partial unwind depth and exact stderr wording, so toolchain/glibc changes can make it flaky.
