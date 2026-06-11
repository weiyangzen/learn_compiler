# Research: sources/elfutils/tests/run-backtrace-fp-core-x86_64.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-fp-core-x86_64.sh`
Purpose: x86_64 frame-pointer fallback core test via `check_core x86_64.fp`. Comments document the intended “CFI compiled but disabled async unwind tables” shape of the fixture. Integration role is guarding against regressions in mixed frame-pointer/CFI unwind heuristics. Risk: fixture semantics are external and static.
