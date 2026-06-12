# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/cmpb-3.c

## Purpose

`cmpb-3.c` exists to validate a PowerPC target-specific behavior. The file's own comments describe it as: Skip powerpc*-*-darwin* powerpc-*-eabi as dropped popcntb_ok.

## Important APIs/Data Structures

The key tested API surface is __builtin_cmpb. Important local helpers/functions are do_compare, expect, main.

## Control Flow

There is effectively no runtime path. The file presents one minimal call site that should be rejected during front-end or target-option checking, and the DejaGnu expectation is anchored to the diagnostic attached to that line.

## Dependencies

Effective-target gates: dg-require-effective-target ilp32 . Option dependencies: dg-options "-mdejagnu-cpu=power6" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The risk surface is diagnostic churn. Backend option plumbing or builtin naming changes can alter the exact error path or wording and break the test even if the rejection remains semantically correct.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target ilp32 . Compilation options: dg-options "-mdejagnu-cpu=power6" . Final pass/fail signals come from: return __builtin_cmpb (a, b);	/* { dg-error "'__builtin_p6_cmpb' requires the '-mcpu=power6' option and either the '-m64' or '-mpowerpc64' option" } */.
