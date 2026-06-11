# Research: sources/elfutils/tests/run-backtrace-core-x32.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-core-x32.sh`
Purpose: wrapper for x32 ABI core backtraces via `check_core x32`. Comments document fixture production with `gcc -mx32 -static`, which matters because x32 is ABI-distinct from x86_64. Integration role is protecting mixed 64-bit register width / 32-bit pointer ABI unwind behavior. Risk: x32 environments are rare, so fixture drift may be hard to notice elsewhere.
