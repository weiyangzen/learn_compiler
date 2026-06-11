# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/gnu-note-properties-selectable-split.inc

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/gnu-note-properties-selectable-split.inc`
Split-note version of the selectable include. It emits one note each for `__property_bti__`, `__property_pac__`, and `__property_gcs__` if enabled. Study note: useful for verifying that selection and splitting interact correctly and do not accidentally depend on note order.
