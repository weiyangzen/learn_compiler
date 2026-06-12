# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/stdarg-6.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets stdarg expansion and save-area analysis. The main exercised entry points are foo and bar, and the harness uses `-O3` plus `-fdump-tree-stdarg` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: PR tree-optimization/56205

## Important APIs/Data Structures
- Function definitions: foo and bar.
- Compiler/runtime built-ins referenced: __builtin_printf and __builtin_vprintf.

## Control Flow
- The executable kernel uses conditional branches, conditional expressions, and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `bar` drives varargs state transitions.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_printf and __builtin_vprintf, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O3 -fdump-tree-stdarg.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "bar: va_list escapes 1, needs to save all GPR units and all FPR units" "stdarg" { target { { i?86-*-* x86_64-*-* } && { ! { ia32 } } } } } } */, /* { dg-final { scan-tree-dump "bar: va_list escapes 1, needs to save all GPR units and all FPR units" "stdarg" { target { powerpc*-*-linux* && ilp32 } } } } */, /* { dg-final { scan-tree-dump "bar: va_list escapes 1, needs to save all GPR units and all FPR units" "stdarg" { target alpha*-*-linux* } } } */, and /* { dg-final { scan-tree-dump "bar: va_list escapes 1, needs to save all GPR units and all FPR units" "stdarg" { target s390*-*-linux* } } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O3.
- Tree dump / statistics outputs requested: -fdump-tree-stdarg.
- Key final assertions: { dg-final { scan-tree-dump "bar: va_list escapes 1, needs to save all GPR units and all FPR units" "stdarg" { target { { i?86-*-* x86_64-*-* } && { ! { ia32 } } } } } }, { dg-final { scan-tree-dump "bar: va_list escapes 1, needs to save all GPR units and all FPR units" "stdarg" { target { powerpc*-*-linux* && ilp32 } } } }, { dg-final { scan-tree-dump "bar: va_list escapes 1, needs to save all GPR units and all FPR units" "stdarg" { target alpha*-*-linux* } } }, { dg-final { scan-tree-dump "bar: va_list escapes 1, needs to save all GPR units and all FPR units" "stdarg" { target s390*-*-linux* } } }, { dg-final { scan-tree-dump "bar: va_list escapes 1, needs to save all GPR units and all FPR units" "stdarg" { target aarch64*-*-* } } }, and { dg-final { scan-tree-dump "bar: va_list escapes 1, needs to save all GPR units" "stdarg" { target { { i?86-*-* x86_64-*-* } && ia32 } } } }.
