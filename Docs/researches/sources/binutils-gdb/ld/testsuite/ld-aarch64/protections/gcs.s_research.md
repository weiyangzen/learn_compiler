# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gcs.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gcs.s`
Executable-side GCS property test. `_start` calls `foo` and includes selectable GNU properties, with macro typo `__splitted_gnu_properties__` controlling include choice. Integration role is checking GCS property propagation. Risk/study: the macro name difference may itself be part of the test harness assumptions.
