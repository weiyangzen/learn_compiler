# Research: sources/gcc/gcc/testsuite/gcc.target/i386/preserve-none-25.c

## Purpose
This file is a GCC `gcc.target/i386` ABI and attribute-semantics test for `preserve_none` and related calling-convention attributes. It is consumed in `compile { target { *-*-linux* && { ! ia32` mode, so success is driven by compiler diagnostics and/or emitted assembly. The reproducer is intentionally small and concentrates the regression trigger inside `entry`.

## Important APIs/Data Structures
- Primary defined functions: `entry`.
- Data structures/state: no nontrivial user-defined data structure; the test mostly relies on scalar locals and compiler metadata.
- ABI/target annotations: attributes `preserve_none`, `no_callee_saved_registers`.

## Control Flow
Control flow is intentionally shallow: the defined helper(s) isolate the exact expression, builtin call, or ABI boundary that should trigger the target-specific behavior.

## Dependencies
- Headers: none explicitly included; the test relies on builtins, scalar C syntax, and DejaGnu directives.
- Harness/compiler dependencies: target options `-O2 -fno-pic -mtune=generic -msse2 -mno-apxf -mtune-ctrl=prologue_using_move,epilogue_using_move`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.

## Risks
- The main risk is silent drift in the exact optimization/backend condition the file was written to pin down, because the source is intentionally minimal.

## Test/Build Signals
- `dg-do`: compile { target { *-*-linux* && { ! ia32
- `dg-options`: `-O2 -fno-pic -mtune=generic -msse2 -mno-apxf -mtune-ctrl=prologue_using_move,epilogue_using_move`
- Expected diagnostics: none; success is driven by compilation, execution, or assembler scanning rather than a forced message.
- Assembler expectations: no explicit scan pattern in this file.
- Runtime/build signals: no extra runtime oracle beyond successful compile/assemble or plain process exit.
