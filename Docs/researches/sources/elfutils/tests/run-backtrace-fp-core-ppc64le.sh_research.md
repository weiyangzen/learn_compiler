# Research: sources/elfutils/tests/run-backtrace-fp-core-ppc64le.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-fp-core-ppc64le.sh`
Purpose: wrapper for PowerPC64LE frame-pointer fallback core tests using `check_core ppc64le.fp`. Dependencies and role mirror the other `fp` scripts. Integration role is architecture-specific coverage when unwind tables are intentionally absent. Risk: coverage details are opaque without reading `backtrace-subr.sh`.
