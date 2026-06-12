# Research: sources/gcc/gcc/testsuite/jit.dg/test-asm.cc

## Purpose
This is the C++ binding counterpart to `test-asm.c`, validating `libgccjit++` support for extended asm, symbolic operands, asm goto, and debug-string generation.

## Important APIs/Data Structures
- Uses wrapper classes `gccjit::context`, `gccjit::function`, `gccjit::block`, and `gccjit::extended_asm`.
- Helper methods mirror the C API flow: `add_extended_asm`, `add_output_operand`, `add_input_operand`, `add_clobber`, and `end_with_extended_asm_goto`.
- Maintains the same functional examples and verification style as the C version.

## Control Flow
- `create_code` constructs multiple asm-focused generated functions using the C++ fluent API.
- `verify_code` resolves functions through the C result API and checks runtime behavior and debug strings.
- Each scenario is isolated into helper constructors/verifiers for readability.

## Dependencies
- Depends on `libgccjit++.h`, the underlying C result API, and `harness.h`.
- Target-restricted to x86-64 because the asm templates are x86-specific.

## Integration Points
- Ensures the C++ wrapper exposes feature parity for one of libgccjit’s most intricate API surfaces.
- Documentation comments point to C++ docs (`docs/cp/topics/asm.rst`), so the file also anchors wrapper documentation.

## Risks
- Wrapper APIs can drift from the C API in subtle ways, especially for fluent chaining and ownership semantics.
- Inline-asm tests remain sensitive to target details and exact debug-string formatting.

## Test/Build Signals
- Runtime behavior and exact debug-string comparisons are both part of the pass condition.
- Success implies both the wrapper and underlying backend support the tested asm features correctly.
