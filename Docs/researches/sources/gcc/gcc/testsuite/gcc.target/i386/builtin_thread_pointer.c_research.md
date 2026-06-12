# Research: sources/gcc/gcc/testsuite/gcc.target/i386/builtin_thread_pointer.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `builtin_thread_pointer.c`.

## Important APIs/Data Structures
- Functions defined: `foo1`, `foo2`, `foo3`
- Builtins/intrinsics touched: `__builtin_thread_pointer`
- Key data structures: arrays `p[4]`, `p[i]`

## Control Flow
The translation unit defines multiple small helpers `foo1`, `foo2`, `foo3`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-mtls-direct-seg-refs -O2 -masm=att`
- Target gating: `/* { dg-require-effective-target tls_native } */`; `/* { dg-final { scan-assembler "movl\[ \t\]*%\[fg\]s:0\\(,%\[a-z0-9\]*,4\\), %eax" { target { ! x32 } } } }  */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler`, `scan-assembler-not` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_thread_pointer`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-mtls-direct-seg-refs -O2 -masm=att`
- Effective-target requirements: `/* { dg-require-effective-target tls_native } */`
- Final checks: `/* { dg-final { scan-assembler "mov\[lq\]\[ \t\]*%\[fg\]s:0, %\[re\]ax" } }  */`; `/* { dg-final { scan-assembler "movl\[ \t\]*%\[fg\]s:16, %eax" } }  */`; `/* { dg-final { scan-assembler "movl\[ \t\]*%\[fg\]s:0\\(,%\[a-z0-9\]*,4\\), %eax" { target { ! x32 } } } }  */`; `/* { dg-final { scan-assembler-not "movl\[ \t\]*%fs:0\\(,%\[a-z0-9\]*,4\\), %eax" { target x32 } } }  */`
