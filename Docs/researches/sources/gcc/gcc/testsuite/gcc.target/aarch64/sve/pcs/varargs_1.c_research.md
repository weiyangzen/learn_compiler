# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/varargs_1.c

## Purpose
This compile-only varargs test checks how a single `svbool_t` travels through `va_arg` when it occupies different argument positions. The focus is the predicate-specific part of the SVE PCS, especially the transition from register-passed optional arguments to stack-passed optional arguments.

## Important APIs/Data Structures
Important APIs are `va_list`, `va_start`, `va_arg`, `svcntp_b8`, `svptrue_pat_b64`, and the five caller/callee pairs `callee_0`/`caller_0`, `callee_1`/`caller_1`, `callee_7`/`caller_7`, and `callee_8`/`caller_8`. The implicit data structure is the ABI layout of a varargs save area for predicates.

## Control Flow
Each callee starts a varargs walk, optionally skips some integer arguments, fetches one `svbool_t`, and converts it into a lane count with `svcntp_b8`. Each caller constructs the same predicate pattern and passes it at a different slot, so the assembly oracles can verify which address register or stack slot the backend uses.

## Dependencies
Dependencies are `arm_sve.h`, `stdarg.h`, LP64 varargs lowering, and DejaGNU body checks. Includes: arm_sve.h, stdarg.h. Directives: { dg-do compile }; { dg-options "-O2 -fno-stack-clash-protection -fno-cprop-registers -fdisable-rtl-combine -g" }; { dg-final { check-function-bodies "**" "" "" { target lp64 } } }

## Integration Points
This file integrates C varargs semantics with the AArch64 SVE predicate calling convention. It is the predicate-specific counterpart to the later `varargs_2_*` vector-element tests and the runtime `varargs_3_*` end-to-end checks.

## Risks
The regex oracles assume specific addressing choices for each argument index and therefore can fail if GCC refactors its varargs helper representation. The file also carries a noted limitation: `callee_8` still needs an explicit `va_list` object that optimization might one day remove.

## Test/Build Signals
Test signals are compile-only `check-function-bodies` scans with `-O2`, disabled cprop/combine to stabilize code shape, and comments that distinguish register versus stack varargs fetches. File directives: { dg-do compile }; { dg-options "-O2 -fno-stack-clash-protection -fno-cprop-registers -fdisable-rtl-combine -g" }; { dg-final { check-function-bodies "**" "" "" { target lp64 } } }

