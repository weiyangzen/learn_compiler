# Research: sources/gcc/gcc/testsuite/gcc.dg/stack-layout-dynamic-1.c

## Purpose
Verifies that runtime-aligned locals are allocated in one prologue pass without later CFA-register rewrites. These tests validate how GCC lays out stack slots in RTL expansion and prologue allocation, especially for scoped temporaries and large/aligned locals.

## Important APIs/Data Structures
Local helpers/functions under test: `foo`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. Target gating matters: /* { dg-require-effective-target ptr32plus } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O0 -fomit-frame-pointer" } */

## Integration Points
Primary integration point: RTL expansion and prologue frame allocation. Assembler scans make the backend code shape part of the contract.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-options "-O0 -fomit-frame-pointer" } */ /* { dg-require-effective-target ptr32plus } */ /* { dg-final { scan-assembler-not "cfi_def_cfa_register" } } */
