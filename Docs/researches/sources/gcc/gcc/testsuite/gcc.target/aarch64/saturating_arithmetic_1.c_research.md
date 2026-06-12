# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/saturating_arithmetic_1.c

## Purpose
- saturating arithmetic lowering coverage for AArch64; the source comment describes it as uadd: dup v([0-9]+).8b, w[01] dup v([0-9]+).8b, w[01] uqadd b([0-9]+), (?:b\2, b\1|b\1, b\2) umov w0, v\3.b\[0\] ret. It centers on backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Macro-level contract: `#define UT unsigned char`; `#define UMAX UCHAR_MAX`; `#define UMIN 0`
- The source acts mainly as a harness shell around included helpers: `limits.h`, `saturating_arithmetic.inc`

## Control Flow
- The visible source file contains almost no executable logic of its own; operational flow is delegated to included helper fragments or the test harness.

## Dependencies
- Direct includes: `limits.h`, `saturating_arithmetic.inc`
- Harness-supplied build flags: `{ dg-options "-O2 --save-temps -fno-schedule-insns2" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 --save-temps -fno-schedule-insns2" }`; `{ dg-final { check-function-bodies " " "" "" } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" "" } }`
