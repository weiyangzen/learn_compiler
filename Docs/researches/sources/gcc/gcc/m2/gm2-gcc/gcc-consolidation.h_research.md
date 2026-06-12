# Research: sources/gcc/gcc/m2/gm2-gcc/gcc-consolidation.h

## Purpose
`gcc-consolidation.h` centralizes the large set of GCC internal headers required by GM2 bridge code. Its role is not abstraction so much as dependency consolidation: front-end bridge files include one header and receive the core GCC tree, diagnostic, CFG, gimple, target, and plugin declarations they need.

## Important APIs/Data Structures
- No functions or new types are defined locally.
- The important “API” is the curated include set: `tree.h`, `input.h`, `diagnostic.h`, `gimple*.h`, `target.h`, `cgraph.h`, `stmt.h`, and many more.
- `<stdbool.h>` is also included so C-style boolean declarations remain available in bridge headers.

## Control Flow
No runtime control flow exists. This file affects compile-time visibility and transitive dependency structure.

## Dependencies
- Directly depends on GCC internal headers and their required ordering.
- Duplicate includes like `predict.h`, `stringpool.h`, `hard-reg-set.h`, and `function.h` are visible; GCC headers generally tolerate this, but it signals manual curation rather than generated dependency management.

## Integration Points
- Every GM2 GCC bridge `.cc` file that includes it effectively opts into GCC-internal APIs.
- It is the shared foundation for files such as `m2assert.cc`, `m2block.cc`, `m2builtins.cc`, and `m2configure.cc`.

## Risks
- Tight coupling to GCC internals means upstream GCC header churn will directly affect this file.
- Consolidated mega-headers can hide which specific dependency a translation unit truly needs, making incremental cleanup harder.
- Include ordering matters in GCC code; changes here can break many files at once.

## Test/Build Signals
- This file’s primary signal is successful compilation of dependent bridge units.
- Regressions will usually appear as missing declarations, macro conflicts, or changed GCC internal APIs rather than runtime failures.
