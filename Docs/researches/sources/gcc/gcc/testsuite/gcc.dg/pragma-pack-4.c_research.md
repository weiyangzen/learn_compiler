# Research: sources/gcc/gcc/testsuite/gcc.dg/pragma-pack-4.c

## Purpose
This file is a GCC testsuite C testcase for `pragma-pack-4.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: PR c/28286. It pins down pragma parsing or pragma-driven semantics, so warnings, side effects, or layout changes must stay consistent across front-end refactors.

## Important APIs/data structures
- Pragmas or target directives exercised directly: #pragma pack(0.5) /* { dg-warning "invalid constant" } */, #pragma pack(push,0.5) /* { dg-warning "invalid constant" } */, #pragma pack(push,x,0.5) /* { dg-warning "invalid constant" } */.

## Control flow
There is little callable surface; the file mainly triggers parser, diagnostics, or dump checks through declarations and directives. Statement-level control flow is intentionally shallow.

## Dependencies
The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-warning` contributes invalid constant. The path `sources/gcc/gcc/testsuite/gcc.dg/pragma-pack-4.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. Pragma parsing and scope handling are central, so subtle diagnostic-stack or state-restoration changes can surface here first. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 7 source lines, 241 bytes, 1 `dg-do` marker(s), 3 `dg-warning` marker(s), pragma coverage.
