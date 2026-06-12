# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/svboolx4_1.c

## Purpose
Extends predicate-tuple ABI coverage to `svboolx4_t`.

## Important APIs/Data Structures
Key SVE/SME data types: `svboolx4_t`.
Local entry points: `ret_p0`, `ret_p1`, `ret_mem`, `load`, `store`, `p0_to_p1`.
Header surface: `arm_sve.h`.

## Control Flow
As with the x2 variant, small functions are checked against explicit assembly-body regexes. This variant also exercises the need to spill and restore `p4` when rotating four predicate registers through the call ABI.
The presence of multiple local functions is deliberate: different functions isolate feature gating, context requirements, or backend-only checks so that one failure mode does not mask another.
There are no ACLE intrinsic calls to sequence here; the compiler front end or backend is being tested through ordinary C constructs, inline asm constraints, or macro-generated type checks instead.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-O2 -fno-schedule-insns -fno-schedule-insns2`.

## Integration Points
The test targets backend tuple-predicate register allocation and call/return lowering for four-register aggregates.

## Risks
This is highly sensitive to backend codegen details, which is why scheduling is disabled in the options.
Backend code-shape checks add sensitivity to optimization and register-allocation changes, not just semantic regressions.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -O2 -fno-schedule-insns -fno-schedule-insns2.
Post-build checks: check-function-bodies "**" "" .
Assembly output is regex-checked with `check-function-bodies`, so backend code shape is part of the pass condition.
