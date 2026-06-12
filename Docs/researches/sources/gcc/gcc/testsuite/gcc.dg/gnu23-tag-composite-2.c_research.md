# Research: sources/gcc/gcc/testsuite/gcc.dg/gnu23-tag-composite-2.c

## Purpose
This file is a GCC language-dialect testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gnu23-tag-composite-2.c`. It validates GNU C front-end behavior for the constructs in the source under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `j`, `k`. Important data-shape coverage comes from structs `buf`, `bar`.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. The source presents one invalid or edge-case declaration after another so that the front end reaches each expected error/warning location in sequence.

## Dependencies
Compiler configuration is part of the dependency surface: `-std=c23`. At harness level it depends on the GCC C front end plus the DejaGnu testsuite machinery interpreting embedded `dg-*` directives.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. Dialect-conformance cases are sensitive to evolving GNU/C23 parsing rules and to decisions about whether legacy GNU behavior remains accepted, pedwarned, or rejected.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-std=c23`. Expected harness checks include 5 expected warning annotation(s).
