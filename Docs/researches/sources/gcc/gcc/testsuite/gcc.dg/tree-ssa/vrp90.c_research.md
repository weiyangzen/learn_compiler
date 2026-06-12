# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp90.c

## Purpose
This file is a tree-SSA value-range propagation regression test in GCC's `gcc.dg` testsuite. It is exercised in `link` mode. It builds small arithmetic and comparison patterns whose optimized ranges are later validated through dump scans, warnings, or self-checking control flow.

## Important APIs/data structures
Defined functions or entrypoints: `main`. Compiler attributes exercised: `noinline, noclone`. Important called APIs: `link_error`, `foo`, `asm`.

## Control flow
The primary definitions are `main`. `main` is the harness entrypoint. Conditional branches distinguish expected and regressed compiler behavior. Loops are present, keeping values live across iterations and exercising dataflow through backedges. The negative path calls `link_error`, turning impossible value combinations into a link-time failure.

## Dependencies
External declarations or helpers: `void link_error (void)`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. The test reaches the link stage so impossible optimization outcomes can be exposed by unresolved or unexpectedly referenced symbols. It is tied to GCC internal dumps or assembler output, so pass naming and emitted textual markers are part of the test contract.

## Risks
These optimizer-facing checks are sensitive to pass scheduling, SSA simplification, and dump text churn. Attribute handling is significant here; changes around `noinline, noclone` could alter the result.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `link`; `dg-options`: `"-O2 -fdump-tree-vrp1"`.
