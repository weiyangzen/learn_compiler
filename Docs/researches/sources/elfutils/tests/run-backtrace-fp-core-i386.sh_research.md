# Research: sources/elfutils/tests/run-backtrace-fp-core-i386.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-fp-core-i386.sh`
Purpose: i386 frame-pointer-only core backtrace wrapper via `check_core i386.fp`. It documents compilation with `-fno-omit-frame-pointer -fno-asynchronous-unwind-tables`. Integration role is fallback unwinding coverage for old/stripped CFI-poor binaries. Risk: helper-driven test with fixture assumptions baked into comments.
