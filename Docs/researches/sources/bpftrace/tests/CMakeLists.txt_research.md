# Research: sources/bpftrace/tests/CMakeLists.txt

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/tests/CMakeLists.txt`
Build script for the main `bpftrace_test` binary and runtime/self/tools test assets. It wires dozens of unit tests, generated test data, sanitizer flags, GTest/GMock/Threads dependencies, and copies runtime fixtures into the build tree. Integration role: defines the repository’s primary C++ test harness composition. Study note: `-Werror=undef` is applied to tests, so test code must be preprocessor-clean.
