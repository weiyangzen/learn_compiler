# Research: sources/gcc/gcc/testsuite/objc.dg/gnu-encoding/struct-layout-1.h

## Purpose
This header is the large type-and-attribute catalog consumed by the generated Objective-C struct-layout tests. It defines the baseline types, vectors, alignment macros, and bookkeeping structures that each generated test instance references.

## Important APIs/data structures
Important macros/constants: `FLDS_MAX`, `FAIL`, `__attribute__`, `BN8`, `BN16`, `BN32`, `BN64`, `BCN`, `BSN`, `BIN`, `BLN`, `ULLONG_MAX`, and 6 more.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
Local headers: `compat-common.h`, `vector-defs.h`. System headers: `<limits.h>`, `<stdarg.h>`, `<stdbool.h>`, `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<mmintrin.h>`, `<xmmintrin.h>`.

## Integration points
The file feeds the GNU Objective-C encoding regression suite, either as a generator input, a runtime helper, or a common support header for generated tests.

## Risks
Key risks are macro-heavy compatibility code is sensitive to header-order and target-macro differences.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
