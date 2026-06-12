# Research: sources/gcc/gcc/testsuite/gcc.dg/c90-intconst-1.c

## Purpose
- This `c90-intconst-1.c` entry is a GCC `gcc.dg` compile test focused on C90 conformance around the constructs exercised in the file. The opening comment frames it as: Test for integer constant types.
- The harness fixes the language mode with `-std=iso9899:1990 -pedantic-errors`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Headers pulled in: `<limits.h>`.
- Macro surface: `ASSERT_CONST_TYPE, type_if_not, type_if, type_comb2, type_comb3, type_comb4, and 32 more`.
- Named data structures and aliases include typedefs `type, typepp, ctype, ctypepp`.
- Callable entry points are limited to function definitions `foo` and prototypes `type_comb2, CHECK_SUFu_TYPE, CHECK_SUFl_TYPE, CHECK_SUFul_TYPE, CHECK_UNSUF_OCTHEX_TYPE, CHECK_OCTHEX_CONST, and 4 more`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.
- Preprocessor expansion is part of the behavior under test, so the effective control flow is established by macro substitution before semantic analysis.

## Dependencies
- Standard and local include dependencies: `<limits.h>`.
- Compiler-mode dependencies are encoded via `-std=iso9899:1990 -pedantic-errors`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.
- Expected compiler-harness interaction is encoded through 3 expected warnings.

## Risks
- Diagnostic matching is the main brittleness point: wording, line offsets, or pedantic classification changes can fail the test without any user-visible compiler regression.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-std=iso9899:1990 -pedantic-errors`.
- Directive counts: `dg-do=1, dg-options=1, dg-warning=3`.
- Preprocessor self-checks: `1` `#error` guards.
