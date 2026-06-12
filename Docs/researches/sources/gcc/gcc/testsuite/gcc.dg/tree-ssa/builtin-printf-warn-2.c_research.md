# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-printf-warn-2.c

PR context: `middle-end/88993`.

## Purpose
Exercises GCC format-overflow diagnostics for `printf`-family builtins, including checked and unlocked variants.

## Important APIs/Data Structures
- Preprocessor scaffolding: `INT_MAX`, `T`.
- Builtins referenced directly: `__builtin___printf_chk`, `__builtin_printf`, `__builtin_printf_unlocked`.
- Relevant API surface includes: `__builtin___printf_chk`, `__builtin_printf`, `__builtin_printf_unlocked`, `test_printf_c_const`, `test_printf_chk_s_const`, `test_printf_ls_const`, `test_printf_s_const`, `test_printf_unlocked_s_const`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
These files are warning matrices rather than runtime programs. Control flow lives mostly in helper macros and small wrappers that instantiate many format strings, widths, precisions, and object-size scenarios so the front end and tree passes emit or suppress diagnostics at the annotated lines.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin___printf_chk`, `__builtin_printf`, `__builtin_printf_unlocked`.
- Target gating and environment assumptions: { dg-require-effective-target int32plus }.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O -Wformat -Wformat-overflow=2 -ftrack-macro-expansion=0" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.
- Warning annotations are part of the integration contract: line-local `dg-warning`, `dg-message`, or `dg-bogus` directives encode the expected user-facing diagnostics alongside optimization behavior.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.
- Target gating matters: removing or changing the effective-target assumptions could turn a valid middle-end regression into a spurious portability failure.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O -Wformat -Wformat-overflow=2 -ftrack-macro-expansion=0" } | { dg-require-effective-target int32plus }.
- Build-time signal also includes the inline diagnostic annotations attached to individual test calls or expressions.
