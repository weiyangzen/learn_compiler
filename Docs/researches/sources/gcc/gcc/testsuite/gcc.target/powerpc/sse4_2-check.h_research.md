# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sse4_2-check.h

## Purpose
This header is the reusable DejaGnu runtime harness for the sse4_2 PowerPC intrinsic tests. It defines the `TEST` entry convention, wraps the family-specific test function in `do_test`, and provides the standalone `main` that sibling test translation units rely on when they include this file.

## Important APIs/Data Structures
Key macros are `TEST`, which names the family-specific entrypoint, and `__VSX_SSE2__` where present, which enables VSX/SSE2 type interoperation before `m128-check.h` is included. Key functions are `do_test` and `main`; the important external dependency is `m128-check.h`, which is expected to provide the `union128*` types and `check_*` helpers used throughout sibling tests.

## Control Flow
Control flow is intentionally thin: `main` calls `do_test`, and `do_test` immediately dispatches to the family-specific function named by `TEST`. The header exists so each concrete test file only needs to provide that function body while the harness supplies a uniform executable entrypoint.

## Dependencies
This file has no direct include list of its own and relies on being included from a surrounding translation unit. Sibling test files depend on this header to supply the executable scaffold, while this header in turn depends on `m128-check.h` for shared vector unions and comparison helpers.

## Integration Points
Its main integration point is textual inclusion from the concrete test sources in the same folder. Those sources set `CHECK_H` or `TEST`, include this header, and thereby bind themselves into the DejaGnu run harness without duplicating the `main` boilerplate.

## Risks
The main risk is silent semantic drift between the scalar expectation code and the backend’s intrinsic lowering, because these tests are intentionally compact and case-specific.

## Test/Build Signals
This header carries no standalone `dg-*` directives. Its build/run signals come indirectly from the sibling `.c` files that include it into DejaGnu-managed translation units.
