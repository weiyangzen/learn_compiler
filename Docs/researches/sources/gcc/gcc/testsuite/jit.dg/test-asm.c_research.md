# Research: sources/gcc/gcc/testsuite/jit.dg/test-asm.c

## Purpose
This is the main C API testcase for libgccjit extended inline assembly on x86-64. It exercises plain asm, symbolic operands, clobbers, asm goto, and debug-string rendering, using executable verification and some documentation-aligned examples.

## Important APIs/Data Structures
- Helpers `make_single_block_func`, `get_desc`, and `get_test_fn` reduce boilerplate.
- Uses `gcc_jit_block_add_extended_asm`, `gcc_jit_extended_asm_add_output_operand`, `...add_input_operand`, `...add_clobber`, and asm-goto support.
- Exports multiple generated functions such as `test_i386_basic_asm_1`, `test_i386_basic_asm_2`, and asm-goto variants.
- Global JIT variables `src` and `dst` support the simple move/add example.

## Control Flow
- `create_code` builds several independent asm-focused functions covering different inline-asm features.
- Debug-string checks validate textual IR rendering for the constructed extended asm nodes.
- `verify_code` resolves each generated symbol, initializes any needed globals, executes the functions, and checks their observable behavior.

## Dependencies
- Depends on libgccjit extended-asm APIs and `harness.h`.
- Target-restricted to x86_64 because the asm templates use x86 instructions like `mov`, `add`, and `bsfl`.
- Comments note that parts of the file are quoted in documentation.

## Integration Points
- This file is both a regression test and an executable documentation source for `docs/topics/asm.rst`.
- It covers backend code generation, operand constraint plumbing, and debug-string introspection in one place.

## Risks
- Highly target-specific and sensitive to assembler syntax details.
- Inline-asm tests can become brittle if operand rendering or debug-string formatting changes while semantics remain correct.
- Combining executable verification with debug-string exactness increases maintenance cost but gives broader coverage.

## Test/Build Signals
- Runtime checks confirm actual asm behavior, such as `dst` becoming `src + 1` and bit-scan results matching expectations.
- Additional exact debug-string assertions validate libgccjit object rendering, not just emitted machine behavior.
