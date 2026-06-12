# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sibcall-7.c

## Purpose
This compile-only test checks indirect sibling-call optimization when the callee address itself is produced from inline assembly into `%eax`.

## Important APIs/Data Structures
The notable object is `int (**bar)(void)`, a pointer to a function pointer. Inline assembly with output constraint `"=a"` forces the value into the accumulator register.

## Control Flow
`foo` declares `bar`, fills it from empty inline asm, and immediately calls `(*bar)()`. Since the value is already in the return/call register path, GCC should avoid inserting extra moves before the tail call. The assembler scan forbids `mov`.

## Dependencies
It depends on non-x32 x86 code generation, inline asm operand handling, and sibcall optimization.

## Integration Points
The file covers a register-constrained corner case that ordinary function pointer tests do not: the callee arrives from asm rather than from a C lvalue loaded in the usual way.

## Risks
The broad `mov` prohibition can fail for unrelated reasons. The test also relies on inline asm semantics staying minimal enough not to block optimization.

## Test/Build Signals
Success is compile-only with no `mov` in the relevant assembly output.
