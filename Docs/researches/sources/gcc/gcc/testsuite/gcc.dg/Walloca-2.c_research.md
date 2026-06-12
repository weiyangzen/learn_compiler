# Research: sources/gcc/gcc/testsuite/gcc.dg/Walloca-2.c

## Purpose
This file is a GCC testsuite regression case whose primary contract is `compile` for `Walloca-2.c` under DejaGnu. It focuses on front-end, middle-end, or diagnostic stability for a narrow historical bug pattern rather than reusable application logic. The executable surface is centered on g1, g2, g3. Scenario shaping options include -Walloca-larger-than=2000 -O2.

## Important APIs/data structures
- Function definitions under test: g1, g2, g3.
- Declared helper or external entry points: f.
- GCC builtins referenced: __builtin_alloca, __builtin_malloc.

## Control flow
Interesting behavior is reached through g1, g2, g3. Visible control constructs include 3 `if`.

## Dependencies
Externally declared symbols consumed here: f. Builtin dependencies: __builtin_alloca, __builtin_malloc. These warning-oriented cases also depend on DejaGnu diagnostic matching, so regex text in comments is part of the effective interface.

## Integration points
`dg-do` directives request compile. `dg-options` supplies -Walloca-larger-than=2000 -O2. `dg-warning` checks expected diagnostics such as may be too large. `dg-bogus` asserts absence of matched diagnostics such as unbounded use of 'alloca'". The testsuite path `sources/gcc/gcc/testsuite/gcc.dg/Walloca-2.c` integrates this file as a directive-driven GCC regression where compile diagnostics, dumps, or runtime behavior are compared against inline expectations.

## Risks
Optimization level is part of the stimulus, so middle-end rewrites can change whether the testcase still exposes the historical bug. Exact diagnostic text and source locations matter, so benign wording changes can require testcase maintenance. Builtin folding or object-size reasoning is central, so improved optimization may legitimately alter diagnostics or code generation. Range and bounds reasoning is the point of the testcase, so analyzer or VRP improvements can legitimately shift expected warnings.

## Test/build signals
Build/test signal summary: 39 source lines, 620 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 2 `dg-warning` markers, 1 `dg-bogus` markers, direct builtin coverage, directive-matched diagnostic or compile coverage.
