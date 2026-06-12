# Research: sources/gcc/gcc/testsuite/gcc.target/i386/rdgsbase-1.c

## Purpose
This file is a GCC `gcc.target/i386` `RDGSBASE` builtin lowering test. It is consumed in `compile { target { ! ia32` mode, so success is driven by compiler diagnostics and/or emitted assembly. The backend/codegen check is expressed with assembler patterns such as `rdgsbase\[ \t]+(%|)eax`.

## Important APIs/Data Structures
- Primary defined functions: none; this file mostly contributes declarations or macro-driven helpers.
- Target-specific APIs/builtins: `_readgsbase_u32`.
- Data structures/state: no nontrivial user-defined data structure; the test mostly relies on scalar locals and compiler metadata.
- ABI/target annotations: behavior is mostly controlled from DejaGnu options rather than in-source attributes/pragmas.

## Control Flow
There is very little dynamic control flow; the test is mainly a declaration plus a single expression, leaving validation to the harness directives.

## Dependencies
- Headers: `immintrin.h`.
- Harness/compiler dependencies: target options `-O2 -mfsgsbase`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.
- Integration with the assembler-output verifier is explicit: DejaGnu scans the generated `.s` for patterns like `rdgsbase\[ \t]+(%|)eax`.

## Risks
- The assembler checks are brittle to instruction spelling, thunk label naming, or optimization reshaping that preserves behavior but changes textual output.

## Test/Build Signals
- `dg-do`: compile { target { ! ia32
- `dg-options`: `-O2 -mfsgsbase`
- Expected diagnostics: none; success is driven by compilation, execution, or assembler scanning rather than a forced message.
- Assembler expectations: `rdgsbase\[ \t]+(%|)eax`
- Runtime/build signals: no extra runtime oracle beyond successful compile/assemble or plain process exit.
