# Research: sources/gcc/gcc/testsuite/c-c++-common/array-6.c

## Purpose
This file is a shared C/C++ frontend or optimizer regression test. It concentrates on `(non-static)|(near initialization)`. The harness mode is driven by `compile`.

## Important APIs and data structures
Defined entry points/helpers include `foo`, `bar`, `baz`, `qux`. The exercised APIs are ordinary calls such as `foo`, `bar`, `baz`, `qux`. Important data shapes include structs `str`, arrays `s[1D]`.

## Control flow
Control is partitioned across helper routines `foo`, `bar`, `baz`, `qux`. The interesting path is the one that should surface or suppress `(non-static)|(near initialization)` according to the embedded directives.

## Dependencies
The file depends on harness-supplied compiler flags `""`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the common C/C++ frontend and optimization pipeline, usually by forcing a compile-time diagnostic or preserving a specific optimized form.

## Risks
The dominant risk is optimizer or frontend drift changing whether the intended shape is diagnosed or preserved. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Harness action: compile.
- Primary compiler options: "".
- Checked diagnostics/output fragments: `(non-static)|(near initialization)`, `(non-static)|(near initialization)`, `(non-static)|(initialization)`, `(non-static)|(near initialization)`, `(non-static)|(near initialization)`, `(non-static)|(initialization)`.
