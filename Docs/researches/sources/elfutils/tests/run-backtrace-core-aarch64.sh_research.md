# Research: sources/elfutils/tests/run-backtrace-core-aarch64.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-backtrace-core-aarch64.sh`
Purpose: per-architecture wrapper selecting AArch64 core-file backtrace validation. The only important symbol is `check_core aarch64` from `backtrace-subr.sh`; comments document that the fixture is a static `backtrace-child` core. Integration role is ensuring the shared helper exercises the AArch64 unwind path with prerecorded artifacts. Risk: almost all logic is hidden in the helper, so this file mostly binds fixture naming and provenance.
