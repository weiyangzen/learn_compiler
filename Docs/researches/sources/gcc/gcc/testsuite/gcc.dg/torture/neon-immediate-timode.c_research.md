# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/neon-immediate-timode.c

## Purpose
This file is an Arm NEON/SVE code-generation and runtime bridge test in GCC's `gcc.dg/torture` testsuite. It is exercised in `unspecified` mode. It compiles a TImode union setup intended to keep a NEON-sized constant live across argument passing and call lowering.

## Important APIs/data structures
Defined entrypoints/helpers: e. Named data structures include unions a. Important called APIs: g.

## Control flow
The main definitions are e.

## Dependencies
The file is mostly self-contained and relies primarily on the GCC testsuite harness rather than project-local libraries.

## Integration points
The file plugs into the GCC DejaGnu testsuite through `dg-*` directives embedded in comments. The harness integration comes from standalone compilation rather than from a full self-contained executable entrypoint.

## Risks
The main risk is that a small-looking testcase may depend on exact optimizer, ABI, or instruction-selection details that are easy to perturb during refactoring.

## Test/build signals
The main build signal is simply whether the testcase compiles or runs successfully under the torture harness.
