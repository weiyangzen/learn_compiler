# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-1.c

## Purpose
Provides a large warning matrix for `sprintf`/checked `sprintf`/varargs variants, validating object-size reasoning and precise `-Wformat-overflow` diagnostics.

## Important APIs/Data Structures
- Preprocessor scaffolding: `FUNC`, `I`, `INT_MAX`, `LLONG_MAX`, `LLONG_MIN`, `MAX`, `MIN`, `T`, `buffer`, `objsize`.
- Builtins referenced directly: `__builtin_f`, `__builtin_object_size`, `__builtin_sprintf`, `__builtin_sprintf_chk`, `__builtin_va_list`, `__builtin_vsprintf`, `__builtin_vsprintf_chk`.
- Relevant API surface includes: `__builtin_sprintf`, `__builtin_vsprintf`, `dummy___snprintf_chk`, `dummy___sprintf_chk`, `dummy___vsnprintf_chk`, `dummy___vsprintf_chk`, `dummy_snprintf`, `dummy_sprintf`, `dummy_vsnprintf`, `dummy_vsprintf`, `test_snprintf_c_const`, `test_snprintf_chk_c_const`, `test_sprintf_c_const`, `test_sprintf_chk_L_const`, `test_sprintf_chk_a_const`, `test_sprintf_chk_c_const`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
These files are warning matrices rather than runtime programs. Control flow lives mostly in helper macros and small wrappers that instantiate many format strings, widths, precisions, and object-size scenarios so the front end and tree passes emit or suppress diagnostics at the annotated lines.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin_f`, `__builtin_object_size`, `__builtin_sprintf`, `__builtin_sprintf_chk`, `__builtin_va_list`, `__builtin_vsprintf`, `__builtin_vsprintf_chk`.
- Target gating and environment assumptions: { dg-require-effective-target int32plus }; T (-1, "%*c",  INT_MAX,     '1');  { dg-warning "writing a terminating nul past the end " "ilp32" { target ilp32 } }; T (-1, "X%*c", INT_MAX - 1, '1');  { dg-warning "writing a terminating nul past the end " "ilp32" { target ilp32 } }; T (-1, "X%*c", INT_MAX,     '1');  { dg-warning "directive output of \[0-9\]+ bytes causes result to exceed .INT_MAX." "lp64" { target lp64 } }.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-Wformat -Wformat-overflow=1 -ftrack-macro-expansion=0" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.
- Warning annotations are part of the integration contract: line-local `dg-warning`, `dg-message`, or `dg-bogus` directives encode the expected user-facing diagnostics alongside optimization behavior.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.
- Target gating matters: removing or changing the effective-target assumptions could turn a valid middle-end regression into a spurious portability failure.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-Wformat -Wformat-overflow=1 -ftrack-macro-expansion=0" } | { dg-require-effective-target int32plus }.
- Build-time signal also includes the inline diagnostic annotations attached to individual test calls or expressions.
