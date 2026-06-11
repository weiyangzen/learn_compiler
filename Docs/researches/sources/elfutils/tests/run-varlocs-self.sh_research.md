# Research: sources/elfutils/tests/run-varlocs-self.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-varlocs-self.sh`
Purpose: smoke-tests `tests/varlocs` on elfutils’ own executables, shared libraries, and objects. Important configuration is the `ELFUTILS_MEMORY_SANITIZER` skip, plus separate `testrun_on_self_exe/lib/obj` helpers and `--exprlocs` for object files. Integration role is crash/assert/leak detection over realistic binaries rather than exact-output validation; risk is limited functional specificity.
