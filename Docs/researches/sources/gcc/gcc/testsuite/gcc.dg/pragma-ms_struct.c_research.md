# Research: sources/gcc/gcc/testsuite/gcc.dg/pragma-ms_struct.c

## Purpose
This file is a GCC testsuite C testcase for `pragma-ms_struct.c`. It is exercised through DejaGnu as a `compile { target *-*-darwin*` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Darwin pragma for __attribute__ ((ms_struct)).. It pins down pragma parsing or pragma-driven semantics, so warnings, side effects, or layout changes must stay consistent across front-end refactors. Scenario-shaping options include -Wall.

## Important APIs/data structures
- Struct types visible to parsing, layout, debug-info, or optimization checks: foo.
- GCC attributes under test: ms_struct.
- Pragmas or target directives exercised directly: #pragma ms_struct on, #pragma ms_struct off, #pragma ms_struct reset, #pragma ms_struct /* { dg-warning "malformed" } */, #pragma ms_struct on top of spaghetti /* { dg-warning "junk" } */.

## Control flow
There is little callable surface; the file mainly triggers parser, diagnostics, or dump checks through declarations and directives. Visible statement structure includes 1 `for`.

## Dependencies
Attribute parsing and propagation matter via ms_struct. Compiler-pass dependencies are selected with options such as -Wall. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile { target *-*-darwin*. `dg-options` contributes -Wall. `dg-warning` contributes malformed, junk. The path `sources/gcc/gcc/testsuite/gcc.dg/pragma-ms_struct.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. Attribute semantics are central, so parser or propagation refactors can invalidate expectations. Pragma parsing and scope handling are central, so subtle diagnostic-stack or state-restoration changes can surface here first. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 21 source lines, 365 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-warning` marker(s), attribute coverage, pragma coverage.
