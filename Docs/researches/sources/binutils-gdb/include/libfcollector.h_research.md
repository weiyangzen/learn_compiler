# Research: sources/binutils-gdb/include/libfcollector.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/libfcollector.h`
Purpose: Fortran interface block for a subset of collector APIs. Important symbols: explicit interfaces for `collector_sample`, `collector_pause`, `collector_resume`, `collector_terminate_expt`. Integration role: enables type-checked calls from Fortran code into the same profiling runtime. Risk: it exposes only the basic subset, not thread or dynamic-function APIs present in the C header.
