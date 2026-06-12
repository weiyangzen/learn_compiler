# Research: sources/gcc/gcc/testsuite/gcc.dg/Waddress-2.c

## Purpose
This file is a GCC testsuite regression case whose primary contract is `compile` for `Waddress-2.c` under DejaGnu. It focuses on front-end, middle-end, or diagnostic stability for a narrow historical bug pattern rather than reusable application logic. The executable surface is centered on func. Scenario shaping options include -Waddress. Source comments record additional intent: PR c/48778.

## Important APIs/data structures
- Function definitions under test: func.
- Preprocessor fixtures: NULL, M1, M2, M3, M4.

## Control flow
Interesting behavior is reached through func. Visible control constructs include 4 `if`, 5 `return`.

## Dependencies
These warning-oriented cases also depend on DejaGnu diagnostic matching, so regex text in comments is part of the effective interface.

## Integration points
`dg-do` directives request compile. `dg-options` supplies -Waddress. The testsuite path `sources/gcc/gcc/testsuite/gcc.dg/Waddress-2.c` integrates this file as a directive-driven GCC regression where compile diagnostics, dumps, or runtime behavior are compared against inline expectations.

## Risks
The main risk is narrow regression drift: small parser, optimizer, or diagnostics changes may invalidate the historical expectation without changing the file's structure much.

## Test/build signals
Build/test signal summary: 24 source lines, 420 bytes, 1 `dg-do` markers, 1 `dg-options` markers, directive-matched diagnostic or compile coverage.
