# Research: sources/gcc/gcc/testsuite/gcc.dg/Waddress-3.c

## Purpose
This file is a GCC testsuite regression case whose primary contract is `compile` for `Waddress-3.c` under DejaGnu. It focuses on front-end, middle-end, or diagnostic stability for a narrow historical bug pattern rather than reusable application logic. The executable surface is centered on test_complex. Scenario shaping options include -Wall.

## Important APIs/data structures
- Function definitions under test: test_complex.
- Declared helper or external entry points: pcf, T.
- Typedef surface: Cflt.

## Control flow
Interesting behavior is reached through test_complex. Statement-level control flow is deliberately shallow to isolate one compiler behavior.

## Dependencies
Externally declared symbols consumed here: pcf, T. These warning-oriented cases also depend on DejaGnu diagnostic matching, so regex text in comments is part of the effective interface.

## Integration points
`dg-do` directives request compile. `dg-options` supplies -Wall. `dg-warning` checks expected diagnostics such as address of '__real__ cf', address of '__imag__ cf', -Waddress. The testsuite path `sources/gcc/gcc/testsuite/gcc.dg/Waddress-3.c` integrates this file as a directive-driven GCC regression where compile diagnostics, dumps, or runtime behavior are compared against inline expectations.

## Risks
Exact diagnostic text and source locations matter, so benign wording changes can require testcase maintenance. Flexible, zero-length, or boundary-sized objects appear in the source, which can expose extension-specific layout differences.

## Test/build signals
Build/test signal summary: 35 source lines, 1242 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 14 `dg-warning` markers, directive-matched diagnostic or compile coverage.
