# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/stdarg-2.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets stdarg expansion and save-area analysis. The main exercised entry points are f1, f2, f3, f4, f5, and f6, and the harness uses `-O2` plus `-fdump-tree-stdarg` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Assume the counters can be number of registers or bytes on 32-bit architecture or bytes on 64-bit architecture.

## Important APIs/Data Structures
- Function definitions: f1, f2, f3, f4, f5, f6, f7, f8, f9, and f10.
- Notable attributes: always_inline.

## Control Flow
- The executable kernel uses self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `f1` drives varargs state transitions.
- `f2` drives varargs state transitions.
- `f3` drives varargs state transitions.

## Dependencies
- External linkage points declared in the file include extern void foo (int, va_list) and extern void bar (int).

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-stdarg.
- Pass/fold success is observed through final dump scans, especially /* First dg-final line after each function is for architectures that use, structure.  Second dg-final line is for architectures that use void *, /* { dg-final { scan-tree-dump "f1: va_list escapes 0, needs to save 0 GPR units and 0 FPR units" "stdarg" { target { { i?86-*-* x86_64-*-* } && { ! { ia32 || llp64 } } } } } } */, and /* { dg-final { scan-tree-dump "f1: va_list escapes 0, needs to save 0 GPR units and 0 FPR units" "stdarg" { target { powerpc*-*-linux* && ilp32 } } } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Volatile memory accesses constrain optimization freedom, so pass changes that are otherwise valid may still fail this test if side-effect ordering shifts.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-stdarg.
- Key final assertions: First dg-final line after each function is for architectures that use, structure.  Second dg-final line is for architectures that use void, { dg-final { scan-tree-dump "f1: va_list escapes 0, needs to save 0 GPR units and 0 FPR units" "stdarg" { target { { i?86-*-* x86_64-*-* } && { ! { ia32 || llp64 } } } } } }, { dg-final { scan-tree-dump "f1: va_list escapes 0, needs to save 0 GPR units and 0 FPR units" "stdarg" { target { powerpc*-*-linux* && ilp32 } } } }, { dg-final { scan-tree-dump "f1: va_list escapes 0, needs to save 0 GPR units and 0 FPR units" "stdarg" { target alpha*-*-linux* } } }, and { dg-final { scan-tree-dump "f1: va_list escapes 0, needs to save 0 GPR units and 0 FPR units" "stdarg" { target s390*-*-linux* } } }.
