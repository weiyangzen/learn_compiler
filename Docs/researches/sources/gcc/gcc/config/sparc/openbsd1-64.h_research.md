# Research: sources/gcc/gcc/config/sparc/openbsd1-64.h

## Purpose
This header enables OpenBSD object-declaration helper support for the SPARC64 target by advertising which generic OpenBSD declaration macros are available.

## Important APIs/Data Structures
- Feature macros `OBSD_HAS_DECLARE_FUNCTION_NAME`, `OBSD_HAS_DECLARE_FUNCTION_SIZE`, and `OBSD_HAS_DECLARE_OBJECT`.

## Control Flow
There is no executable flow. Inclusion of these macros causes shared OpenBSD support code to emit the corresponding declaration/size/object directives.

## Dependencies
It relies on broader OpenBSD target support interpreting the `OBSD_HAS_*` feature macros.

## Integration Points
This file is a tiny capability overlay used alongside `openbsd64.h` and generic OpenBSD/SPARC configuration.

## Risks
The risk is declarative: setting a capability macro incorrectly would make shared support assume assembler or object-format features that may not actually exist.

## Test/Build Signals
The main signals are successful assembly of function/object declarations on OpenBSD SPARC64 targets and clean integration with shared OpenBSD support headers.
