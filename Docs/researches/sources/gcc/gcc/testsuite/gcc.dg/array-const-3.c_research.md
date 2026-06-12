# Research: sources/gcc/gcc/testsuite/gcc.dg/array-const-3.c

## Purpose
Test for array designators not integer constant expressions but folding to integer constants (used in Linux kernel, <http://gcc.gnu.org/ml/gcc/2009-04/msg00611.html>). It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
File-scope objects or static assertions: int a[] = { [1 ? 1 : i] = 0 }. External interfaces referenced: extern int i.

## Control Flow
The file has little executable flow and instead relies on declaration layout or static constraints to trigger the intended compiler behavior.

## Dependencies
Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-message, dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-std=gnu99 -pedantic-errors" } */ | /* { dg-message "near initialization" "near init" { target *-*-* } .-1 } */. Signal summary: warnings=0, errors=1, bogus-checks=0, messages=1, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
