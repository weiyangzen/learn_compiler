# Research: sources/gcc/gcc/testsuite/gcc.target/mips/va-arg-1.c

## Purpose
This MIPS testsuite file targets calling convention and varargs lowering. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Important types or tagged objects: `__attribute__`, `empty`. Attributes explicitly exercised include `aligned(16`, `noinline`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
System/toolchain includes: `<stdarg.h>`. Execution coverage is gated by `{ dg-do run { xfail { mips_eabi && { hard_float && ilp32 } } } }`.

## Integration Points
The file plugs directly into the MIPS backend path for calling convention and varargs lowering.

## Risks
Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do run { xfail { mips_eabi && { hard_float && ilp32 } } } }. Guards: { dg-do run { xfail { mips_eabi && { hard_float && ilp32 } } } }.
