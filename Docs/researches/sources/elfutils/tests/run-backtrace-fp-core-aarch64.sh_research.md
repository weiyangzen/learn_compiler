# Research: sources/elfutils/tests/run-backtrace-fp-core-aarch64.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-fp-core-aarch64.sh`
Purpose: AArch64 frame-pointer fallback core test, selecting `check_core aarch64.fp`. Comments matter: fixture was built without async unwind tables but with frame pointers, so it stresses non-CFI unwinding. Integration role is ensuring libdwfl can walk FP chains when `.eh_frame` is absent/limited. Risk: the important behavior is encoded in fixture provenance, not local assertions.
