# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/stack_clash_2_128.c

## Purpose
This file is the `128`-bit fixed-width VLS companion to `stack_clash_2.c`. It replays the same mixed-frame scenarios with deterministic byte sizes so GCC’s interaction between SVE saves, GPR saves, stack arguments, and `alloca` can be checked with exact assembly patterns.

## Important APIs/Data Structures
The important entry points remain `test_1` through `test_11`, along with `take_stack_args`, `svptrue_b8`, `svptrue_b16`, and `svdup_s32`. The main data structure is a fixed-size stack frame that now has explicit byte offsets for each SVE or GPR save slot.

## Control Flow
Control flow is identical to the scalable baseline but the expected frame math is concrete. The first heavy case allocates roughly 32 bytes before saving state, later cases add stack arguments or dynamic `alloca` storage, and the comments assert exactly how the save area is found again for reloads at `128` bits.

## Dependencies
Dependencies are VLS lowering under `-msve-vector-bits=128`, the external `take_stack_args`, stack-clash protection, and body matching. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; { dg-options "-O -fshrink-wrap -fstack-clash-protection -msve-vector-bits=128 -g" }; { dg-final { check-function-bodies "**" "" "" { target { aarch64_little_endian && lp64 } } } }

## Integration Points
These files integrate the same backend subsystems as `stack_clash_2.c` but are easier to debug because each vector width forces a particular frame footprint and `ptrue` pattern. They are especially useful for catching width-dependent offset bugs.

## Risks
The width-specific bodies are brittle with respect to harmless offset changes and save-slot packing decisions. Any backend refactor that reorders GPR versus SVE saves will need corresponding regex updates even if semantics stay unchanged.

## Test/Build Signals
Test signals are compile-only `check-function-bodies` scans with `-msve-vector-bits=128` and concrete predicate widths such as `ptrue p0.b using vl16`. File directives: { dg-do compile }; { dg-options "-O -fshrink-wrap -fstack-clash-protection -msve-vector-bits=128 -g" }; { dg-final { check-function-bodies "**" "" "" { target { aarch64_little_endian && lp64 } } } }

