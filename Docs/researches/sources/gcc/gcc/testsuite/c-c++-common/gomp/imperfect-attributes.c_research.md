# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/imperfect-attributes.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite tests GCC’s handling of imperfectly nested loops in collapse, ordered, tile, unroll, and scan contexts. It uses `imperfect-attributes.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `for`. Local helper/API symbols: `imperfect1`, `perfect1`, `imperfect2`, `perfect2`, `imperfect3`, `perfect3`, `do_something`.

## Control Flow
The body deliberately interleaves loops, labels, barriers, branches, or side statements between nested loops. GCC must decide whether the nest remains canonical enough for `collapse`, `ordered`, `tile`, `unroll`, or `scan`; most negative cases fail exactly at the boundary between perfectly nested and intervening code.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct. Loop-canonicalization and nesting diagnostics are sensitive to parser changes, especially around labels, attributes, and side statements in intervening code.

## Test/Build Signals
`dg-do` directives request `compile { target { c || c++11`. The file encodes 5 expected `dg-error` diagnostics.
