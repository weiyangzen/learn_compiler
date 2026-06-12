# Research: sources/gcc/gcc/testsuite/gcc.dg/gnu99-static-1.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gnu99-static-1.c`. It exercises it is a constraint violation for a static function to be declared but not defined if it is used except in a sizeof expression whose result is an integer constant. In GNU C, we need to consider __typeof__ and __alignof__ as well. __alignof__ always returns a constant, so static functions can always be used therein. __typeof__ evaluates its argument iff it has variably modified type. under `compile` mode.

## Important APIs/Data Structures
Externally declared or prototype-only functions include `f0`, `f1`, `f4`; these act as placeholders for type checking, lowering, or unresolved-link tests rather than as implemented helpers here. Language-extension surfaces explicitly exercised here include `__typeof__`, `__typeof`.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. The source presents one invalid or edge-case declaration after another so that the front end reaches each expected error/warning location in sequence.

## Dependencies
Compiler configuration is part of the dependency surface: `-O2 -std=gnu99 -pedantic-errors`. The file also depends on external declarations such as `f0`, `f1`, `f4`, which are used to make calls, type checks, or pragma clauses meaningful without defining full implementations here. At harness level it depends on the GCC C front end plus the DejaGnu testsuite machinery interpreting embedded `dg-*` directives.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. Dialect-conformance cases are sensitive to evolving GNU/C23 parsing rules and to decisions about whether legacy GNU behavior remains accepted, pedwarned, or rejected.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-O2 -std=gnu99 -pedantic-errors`. Expected harness checks include 2 expected error annotation(s).
