# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-snprintf-warn-1.c

## Purpose
Exercises GCC `-Wformat-truncation` reasoning for `snprintf` over fixed buffers, range-bounded arguments, caret diagnostics, and regression cases that must not warn.

## Important APIs/Data Structures
- Preprocessor scaffolding: `R`, `T`, `buffer`.
- Builtins referenced directly: `__builtin_snprintf`.
- Relevant API surface includes: `__builtin_snprintf`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
These files are warning matrices rather than runtime programs. Control flow lives mostly in helper macros and small wrappers that instantiate many format strings, widths, precisions, and object-size scenarios so the front end and tree passes emit or suppress diagnostics at the annotated lines.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin_snprintf`.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -Wformat -Wformat-truncation=1 -ftrack-macro-expansion=0" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.
- Warning annotations are part of the integration contract: line-local `dg-warning`, `dg-message`, or `dg-bogus` directives encode the expected user-facing diagnostics alongside optimization behavior.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.
- Use of `volatile` anchors means minor optimizer reorderings can invalidate the intended observation points if a pass stops respecting those anchors in the same way.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -Wformat -Wformat-truncation=1 -ftrack-macro-expansion=0" }.
- Build-time signal also includes the inline diagnostic annotations attached to individual test calls or expressions.
