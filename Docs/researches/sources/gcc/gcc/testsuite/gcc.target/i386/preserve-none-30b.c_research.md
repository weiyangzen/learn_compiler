# Research: sources/gcc/gcc/testsuite/gcc.target/i386/preserve-none-30b.c

## Purpose
This file is a GCC `gcc.target/i386` ABI and attribute-semantics test for `preserve_none` and related calling-convention attributes. It is consumed in `compile { target { *-*-linux* && maybe_x32` mode, so success is driven by compiler diagnostics and/or emitted assembly.

## Important APIs/Data Structures
- Primary defined functions: none; this file mostly contributes declarations or macro-driven helpers.
- Data structures/state: no nontrivial user-defined data structure; the test mostly relies on scalar locals and compiler metadata.
- ABI/target annotations: behavior is mostly controlled from DejaGnu options rather than in-source attributes/pragmas.

## Control Flow
There is very little dynamic control flow; the test is mainly a declaration plus a single expression, leaving validation to the harness directives.

## Dependencies
- Headers: `preserve-none-30a.c`.
- Harness/compiler dependencies: target options `-O2 -mx32 -fno-pic -mtune=generic -msse2 -mno-apxf -mtune-ctrl=prologue_using_move,epilogue_using_move`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.

## Risks
- The main risk is silent drift in the exact optimization/backend condition the file was written to pin down, because the source is intentionally minimal.

## Test/Build Signals
- `dg-do`: compile { target { *-*-linux* && maybe_x32
- `dg-options`: `-O2 -mx32 -fno-pic -mtune=generic -msse2 -mno-apxf -mtune-ctrl=prologue_using_move,epilogue_using_move`
- Expected diagnostics: none; success is driven by compilation, execution, or assembler scanning rather than a forced message.
- Assembler expectations: no explicit scan pattern in this file.
- Runtime/build signals: no extra runtime oracle beyond successful compile/assemble or plain process exit.
