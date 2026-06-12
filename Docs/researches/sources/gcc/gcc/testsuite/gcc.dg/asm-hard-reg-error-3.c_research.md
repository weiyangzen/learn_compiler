# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-hard-reg-error-3.c

## Purpose
Test register pairs. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
The visible API surface is minimal: the harness directives and a compact test entrypoint are the main contract in this file.

## Control Flow
Observable branching/iteration constructs: if x1. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile { target arm*-*-* s390-*-* } } */ | /* { dg-options "-std=c99" } we need long long */ | /* { dg-additional-options "-mcpu=unset -march=armv7-a+fp -marm" { target arm*-*-* } } */. Signal summary: warnings=0, errors=4, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=2, skip-rules=0.
