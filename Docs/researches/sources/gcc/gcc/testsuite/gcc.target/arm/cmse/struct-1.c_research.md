# Research: sources/gcc/gcc/testsuite/gcc.target/arm/cmse/struct-1.c

## Purpose
This file acts as a runtime regression or behavior check for Arm CMSE / TrustZone-M validated through post-build pattern matching.

## Important APIs/Data Structures
Defined functions/symbol entry points: foo, main.
Externally referenced calls or builtin-like entry points: __builtin_abort.
Data-shape declarations include typedef aliases test_st.
Compiler/runtime builtins or ABI hooks touched here: __builtin_abort.
Notable target-specific mechanisms: cmse_nonsecure_entry attribute, abort-based failure path.

## Control Flow
Primary control flow is split across: `foo`, `main`.
Conditional branches are explicit in the source, often to encourage a specific conditional instruction sequence, compare folding, or IT-block layout.
Runtime variants use `abort` as the failure sink; success is silent and returns normally from `main` or the checked helper.
Post-compilation validation is driven by dejagnu scans over assembly, function bodies, or ELF attributes rather than by verbose runtime logging.

## Dependencies
Harness directives in play: `dg-options` x1, `dg-final` x8.
The test is sensitive to target configuration: Arm CMSE / TrustZone-M.

## Integration Points
Exercises the Arm CMSE lowering path, especially how GCC emits secure gateway entry points, nonsecure call sequences, and register/FPU clearing around those boundaries.

## Risks
Assembler/body regex checks are brittle: legitimate backend changes in register allocation, instruction spelling, scheduling, or canonicalization can require test updates even when behavior remains correct.
Runtime coverage is narrow and usually asserts only representative values or simple invariants; regressions outside those cases may go unnoticed.

## Test/Build Signals
Build knobs are encoded directly in the source via: `dg-options "--save-temps -mcmse -Wl,--section-start,.gnu.sgstubs=[cmse_sgstubs]"`.
Pass/fail is determined through positive assembler scans.
There are 8 `dg-final` assertions in this file.
