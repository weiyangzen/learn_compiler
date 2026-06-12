# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-unsequenced-2.c

## Purpose
Test unsequenced attribute: valid uses. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `f10`, `f11`, `g`, `h`.
- Attribute-related surface: `__attribute__`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-O2 -fdump-tree-optimized" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-unsequenced-2.c`, so exact source spelling and line placement are part of the contract.
- Post-compile validation inspects dumps or assembly through directives like `/* { dg-final { scan-tree-dump-times " f1 \\\(\\\);" 1 "optimized" } } */`; `/* { dg-final { scan-tree-dump-times " f2 \\\(\\\);" 1 "optimized" } } */`; `/* { dg-final { scan-tree-dump-times " f12 \\\(\\\);" 1 "optimized" } } */`.

## Risks
- The main risk is semantic drift between the test's narrow expectation and later compiler changes that preserve user-visible behavior but alter internal form.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-O2 -fdump-tree-optimized" } */`.
- Dump/assembly scan signals: `/* { dg-final { scan-tree-dump-times " f1 \\\(\\\);" 1 "optimized" } } */`; `/* { dg-final { scan-tree-dump-times " f2 \\\(\\\);" 1 "optimized" } } */`; `/* { dg-final { scan-tree-dump-times " f12 \\\(\\\);" 1 "optimized" } } */`; `/* { dg-final { scan-tree-dump-times " f13 \\\(\\\);" 1 "optimized" } } */`.
