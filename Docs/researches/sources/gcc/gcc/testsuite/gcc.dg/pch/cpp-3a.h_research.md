# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/cpp-3a.h

## Purpose
Small helper header that includes `cpp-3b.h` so `cpp-3.c` can verify nested include tracing.

## Important APIs/Data Structures
- Relevant macros/directives: `CPP_3A_H`.
- The header itself is the payload that gets precompiled; its value comes from repeated inclusion or import behavior rather than standalone execution.

## Control Flow
There is no standalone execution path in this file. Control flow comes from how other listed translation units include or import it, often repeatedly, to change parsing, packing, or crash-origin context.

## Dependencies
- Source-level dependencies: `#include "cpp-3b.h"`.

## Integration Points
- Listed-file consumers or companions: `sources/gcc/gcc/testsuite/gcc.dg/pch/cpp-3.c`.
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
