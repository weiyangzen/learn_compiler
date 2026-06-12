# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/alloca-1-dead-O0-sm_30.c

## Purpose
This NVPTX testsuite file targets dynamic stack allocation lowering. The active entry points are `f`.

## Important APIs/Data Structures
Defined functions: `f`. Builtin or runtime touchpoints: `__builtin_alloca`.

## Control Flow
`f` forces automatic stack allocation and then consumes the allocated storage so the lowering remains observable.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options {-O0 -mno-soft-stack} }`, `{ dg-additional-options -march=sm_30 }`.

## Integration Points
The file plugs directly into the NVPTX backend path for dynamic stack allocation lowering. Success is judged through diagnostic matching rather than through a complex user-facing API.

## Risks
Negative tests are sensitive to exact diagnostic wording and parser range checks.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options {-O0 -mno-soft-stack} }; { dg-additional-options -march=sm_30 }. Expected diagnostics: `{ dg-message {sorry, unimplemented: dynamic stack allocation not supported} {} { target *-*-* } .-1 }`.
