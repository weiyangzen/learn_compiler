# Research: sources/elfutils/tests/thread-safety-subr.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/thread-safety-subr.sh`
Purpose: shared precheck for thread-safety tests. Important symbol is `check_thread_safety_enabled()`, which reads `USE_LOCKS` from `config.h` and exits `77` when locking support is absent. Integration role is skipping tests that would be meaningless without internal locking; risk is dependence on a specific generated-config macro format.
