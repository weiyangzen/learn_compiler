# Research: sources/elfutils/tests/run-bug1-test.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-bug1-test.sh`
Purpose: regression test for read/write mmap handling using `${abs_builddir}/rdwrmmap` on `testfile28` and `testfile29`. It runs the tool, then byte-compares each result with a `.rdwr` golden file. Integration role is low-level ELF mutation/mmap correctness. Risk: only two fixtures are covered and the bug context is not described here.
