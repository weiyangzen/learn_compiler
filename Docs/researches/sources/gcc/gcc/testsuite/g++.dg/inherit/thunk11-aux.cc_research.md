# Research: sources/gcc/gcc/testsuite/g++.dg/inherit/thunk11-aux.cc

## Purpose
This file is a GCC testsuite artifact for inheritance layout, thunk generation, or dispatch mechanics. It uses `thunk11-aux.cc` to lock in a narrow regression scenario rather than provide reusable production logic. The harness advertises DejaGnu action `compile` and primary options `-O2`.

## Important APIs/data structures
- Direct includes that shape semantics: "thunk11.h".

## Control flow
The file is primarily declarative; diagnostics or codegen are triggered by declarations, initializers, templates, or attributes rather than long function bodies. Statement-level flow is minimal, which is typical for a focused regression testcase.

## Dependencies
Direct include dependencies: "thunk11.h".

## Integration points
Harness action: compile. Primary compile/run options: -O2. The file participates directly as a translation unit in the GCC testsuite, with success defined by compilation, diagnostics, assembly shape, or runtime behavior recorded in `dg-*` directives.

## Risks
The testcase is option-sensitive, so optimizer, sanitizer, module, coroutine, or LTO pipeline changes can legitimately move the observed behavior.

## Test/build signals
Build/test signal summary: 4 lines, 67 bytes, 1 `dg-do` markers, 1 `dg-options` markers, translation-unit style participation.
