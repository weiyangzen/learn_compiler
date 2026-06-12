# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/saves_4_be.c

## Purpose
This compile-only file checks the full callee-saved SVE spill pattern for a big-endian caller that owns live SVE state and then calls a standard PCS callee with the address of a local SVE object. Its job is to prove that GCC preserves the SVE save set with the endianness-appropriate memory form.

## Important APIs/Data Structures
The only explicit API is `void standard_callee(__SVInt8_t *)`, but the real data structure is the VL-scaled save area holding `p4`-`p15` and `z8`-`z23`. The local temporary `tmp` is also important because taking its address forces a standard-PCS call edge.

## Control Flow
Control flow is straight-line: create a frame, allocate an extra VL block for the outgoing object, spill the preserved predicate and vector registers using predicate saves plus `st1d`/`ld1d` lanes for part of the vector bank, call `standard_callee`, reload the same registers, and return.

## Dependencies
Dependencies are the external callee, the builtin SVE scalar type spelling `__SVInt8_t`, endianness-sensitive AArch64 SVE lowering, and DejaGNU body matching. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-O -mbig-endian -fno-stack-clash-protection -g" }; { dg-final { check-function-bodies "**" "" "" { target lp64 } } }

## Integration Points
This test integrates front-end type lowering, frame-layout code, and the AArch64 SVE callee-save expander. It specifically guards mixed PCS interaction where an SVE-aware function calls a standard PCS function through a pointer to local SVE storage.

## Risks
The body regex is broad but still brittle. Backend changes in save ordering, frame-pointer placement, or the chosen store idiom for big-endian vectors can trigger failures even when the ABI remains valid.

## Test/Build Signals
Test signals are compile-only `check-function-bodies` scans under LP64 with explicit endian flags and `-fno-stack-clash-protection` to keep the prologue stable. File directives: { dg-do compile }; { dg-options "-O -mbig-endian -fno-stack-clash-protection -g" }; { dg-final { check-function-bodies "**" "" "" { target lp64 } } }

