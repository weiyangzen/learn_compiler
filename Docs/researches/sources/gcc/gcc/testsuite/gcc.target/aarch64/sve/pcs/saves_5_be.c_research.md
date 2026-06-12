# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/saves_5_be.c

## Purpose
This source tests shrink-wrapped SVE save logic on big-endian AArch64 when only an unlikely branch performs a standard PCS call. The purpose is to ensure GCC keeps the hot path small while still expanding the necessary full save set before the cold `bl standard_callee` edge.

## Important APIs/Data Structures
The exposed function is `calls_standard(__SVInt8_t x, int y)`. Important state includes the inline-asm clobber on `z8`, the `__builtin_expect(y, 0)` hint that creates a cold branch, and the VL-scaled save area for callee-saved SVE registers.

## Control Flow
Control flow is branch-driven by design. The function establishes a frame, preserves enough SVE state for the hot return path, tests `y`, and then follows a split hot/cold shape where endian-aware saves for low callee-saved vectors are always present, and the rest of the predicate/vector bank is only materialized on the cold call edge. The assembly regex deliberately matches both the fast return and the expanded cold call sequence.

## Dependencies
Dependencies are the builtin SVE type `__SVInt8_t`, the external `standard_callee`, shrink-wrap-aware prologue generation, and endian-specific save lowering. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-O -mbig-endian -fno-stack-clash-protection -g" }; { dg-final { check-function-bodies "**" "" } }

## Integration Points
The file integrates branch prediction, register allocation, shrink-wrap, and the SVE callee-save machinery. It protects a backend corner where saving too much on the hot path or too little on the cold path would both be regressions.

## Risks
This is a fragile oracle because small scheduling changes around the `cbnz` split can break the regex. The big-endian variant is especially sensitive to the exact `st1d`/`ld1d` form chosen for part of the vector bank.

## Test/Build Signals
Build signals are compile-only body scans with explicit endian flags, no stack-clash protection, and embedded regexes that distinguish hot-path and cold-path save behavior. File directives: { dg-do compile }; { dg-options "-O -mbig-endian -fno-stack-clash-protection -g" }; { dg-final { check-function-bodies "**" "" } }

