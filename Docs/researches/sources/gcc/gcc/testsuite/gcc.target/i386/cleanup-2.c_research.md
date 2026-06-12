# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cleanup-2.c

## Purpose
This is a runtime regression test for the i386 backend or headers. It executes the compiled program and uses assertions, `abort`, or comparison helpers to validate the targeted x86 behavior directly.

## Important APIs/Data Structures
- Functions defined: `force_unwind_stop`, `force_unwind`, `counter`, `handler`, `__attribute__`, `bar`, `fn0`, `main`
- Relevant attributes: `unused`, `noinline`, `cleanup (counter`, `aligned(16`, `cleanup (handler`
- Key data structures: arrays `tmp[4]`, `buf[256]`; structs `_Unwind_Exception`, `_Unwind_Context`
- Included files: `unwind.h`, `stdlib.h`, `stddef.h`, `string.h`, `stdio.h`, `unistd.h`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `fn0` before returning success or triggering a failure path.

## Dependencies
- Headers/templates: `unwind.h`, `stdlib.h`, `stddef.h`, `string.h`, `stdio.h`, `unistd.h`
- Compiler options: `-fexceptions -fnon-call-exceptions -fasynchronous-unwind-tables -O2 -fno-stack-protector`
- Target gating: `/* { dg-do run { target { *-*-linux* && { ! ia32 } } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.

## Risks
- Runtime outcomes may depend on host CPU feature availability, library behavior, or floating-point environment details when the test is executed natively.

## Test/Build Signals
- Harness mode: `run`
- Primary options: `-fexceptions -fnon-call-exceptions -fasynchronous-unwind-tables -O2 -fno-stack-protector`
