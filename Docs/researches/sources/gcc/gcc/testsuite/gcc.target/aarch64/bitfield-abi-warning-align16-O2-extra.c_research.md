# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bitfield-abi-warning-align16-O2-extra.c

## Purpose
This file is a configuration wrapper for the bitfield ABI warning test suite with `ALIGN` forced to `16` and extra optimization settings enabled. It verifies both the generated masking code and the exact ABI-change notes GCC emits for many bitfield-passing scenarios.

## Important APIs/Data Structures
The critical integration point is the include of `bitfield-abi-warning.h`, which contributes the actual struct definitions and functions. Locally, the file defines `ALIGN 16` and carries a large matrix of `dg-note` expectations keyed to specific call sites. Headers/templates referenced: `"bitfield-abi-warning.h"`. Key macros: `ALIGN`.

## Control Flow
The preprocessor first sets the alignment configuration, then includes the shared header that emits the actual functions and calls. DejaGnu validates both assembly counts for particular `and` instructions and the presence of dozens of ABI-change notes at fixed source lines.

## Dependencies
Dependencies are the included header template, `-O2 -fno-stack-protector -save-temps`, and DejaGnu's ability to match many note diagnostics in one translation unit. Local integration files named by this source: `bitfield-abi-warning.h`.

## Integration Points
It integrates with GCC's ABI warning machinery for changed parameter passing conventions, especially for aligned bitfield aggregates, and with the backend's register/stack passing code generation.

## Risks
This test is highly brittle: line-number drift, note wording changes, or any restructuring of the included header can invalidate a large number of expectations at once.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O2 -fno-stack-protector -save-temps" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "and\tw0, w2, 1" 12 } } */`; `/* { dg-final { scan-assembler-times "and\tw0, w1, 1" 10 } } */`. Expected diagnostics: `/* { dg-note {parameter passing for argument of type 'struct S1' changed in GCC 9.1} "" { target *-*-* } 47 } f1 */`; `/* { dg-note {parameter passing for argument of type 'struct S2' changed in GCC 9.1} "" { target *-*-* } 48 } f2 */`; `/* { dg-note {parameter passing for argument of type 'struct S4' changed in GCC 9.1} "" { target *-*-* } 49 } f4 */`; `/* { dg-note {parameter passing for argument of type 'struct S8' changed in GCC 9.1} "" { target *-*-* } 50 } f8 */`; `/* { dg-note {parameter passing for argument of type 'struct Sp' changed in GCC 13.1} "" { target *-*-* } 53 } fp */`; `/* { dg-note {parameter passing for argument of type 'struct S1p' changed in GCC 13.1} "" { target *-*-* } 54 } f1p */`.
