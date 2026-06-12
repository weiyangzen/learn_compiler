# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/sel_u64.c

## Purpose
Checks that `sel_u64` lowers vector selection on unsigned 64-bit int to a single predicated `sel` instruction.

## Important APIs/Data Structures
- Exercises `svsel` and overloaded `svsel`.
- Uses `TEST_UNIFORM_Z` to cover destination aliasing against both candidate input vectors.

## Control Flow
- The file contains tied-first, tied-second, and untied cases, all in straight-line macro-generated wrappers.
- The predicate argument chooses which source vector feeds each lane; the regex comments only permit `sel` plus `ret`.

## Dependencies
- Includes `test_sve_acle.h` and the SVE ACLE headers that it pulls in.
- Checked by GCC dejagnu assembly matching rather than runtime execution.

## Integration Points
- Validates vector `sel` lowering for the exact element type in the filename.
- Confirms that typed and overloaded API spellings converge to the same opcode.

## Risks
- Operand-order mistakes in the backend are easy to make because all operands share a vector register class.
- The tests do not execute values, so semantic swaps are caught only if they change the emitted operand order.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: a single `sel z?.<lane>, p?, z?, z?` instruction in each body.
- Harness macros used: TEST_UNIFORM_Z.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: sel_u64_tied1, sel_u64_tied2, sel_u64_untied.
