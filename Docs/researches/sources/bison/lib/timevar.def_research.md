# Research: sources/bison/lib/timevar.def

## Purpose
This definition file enumerates the timing categories Bison uses to measure compiler and parser-generator phases. Its purpose is to act as a shared data list consumed by timing code rather than as a standalone compilation unit.

## Important APIs/Data Structures
The central data structure is the repeated `DEFTIMEVAR(id, name)` macro invocation list, with identifiers such as `tv_total`, `tv_reader`, `tv_parsing`, `tv_lalr`, `tv_ielr_phase1`, `tv_parser`, and `tv_free`. The file is effectively an X-macro table.

## Control Flow
There is no runtime control flow here. Consumers include this file with different `DEFTIMEVAR` macro definitions to generate enums, tables, or reporting code from the same authoritative list.

## Dependencies
It depends on external consumers like `timevar.h` and `timevar.c`, as noted in the comments, and on the preprocessor/X-macro pattern being used consistently. The file itself only carries identifiers and human-readable labels.

## Integration Points
This file integrates with Bison's performance-reporting subsystem by naming phases across reading, grammar processing, output generation, and cleanup. It is also a useful index of which high-level pipeline stages the project considers measurable.

## Risks
The risk is consistency drift: adding a new timing phase elsewhere without adding it here breaks the single-source-of-truth pattern, while renaming identifiers or labels can silently alter reports. Because the file is declarative, mistakes propagate wherever the macro table is reused.

## Test/Build Signals
The build/test signal is indirect: successful consumers should expand this file into timing enums or report tables without compile errors. The presence of granular IELR phases and output categories is also a signal about the intended detail level of runtime instrumentation.
