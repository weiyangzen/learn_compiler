# Research: sources/gcc/gcc/testsuite/jit.dg/test-noinline-attribute.c
## Purpose
Checks that the function attribute `GCC_JIT_FN_ATTRIBUTE_NOINLINE` survives optimization and prevents inlining of one internal helper while another helper is optimized away.

## Important APIs/Data Structures
Uses helper `create_function` to synthesize small internal integer functions containing empty extended asm and a constant return. The key APIs are `gcc_jit_function_add_attribute`, `gcc_jit_block_add_extended_asm`, optimization-level configuration through `gcc_jit_context_set_int_option`, and compile-to-assembler harness mode.

## Control Flow
`set_options` forces `-O2`. `create_code` emits `not_removed`, tags it `noinline`, emits `removed` without the attribute, then builds `foo` that sums calls to both helpers and returns the total. There is no runtime verification; the outcome is judged from the assembler.

## Dependencies
Depends on `libgccjit.h` and `harness.h`. The test is gated to `x86_64` and compile-only execution.

## Integration Points
This file sits at the boundary between libgccjit IR attributes and GCC optimization decisions visible in final assembly naming and presence.

## Risks
Attribute propagation can be lost during lowering or IPA passes. The test also depends on target-specific naming conventions such as `.isra.0`, so backend naming changes may affect signal quality.

## Test/Build Signals
Dejagnu checks require the assembler file to exist, require `not_removed` and `foo` symbols to remain, and require the optimized-away helper symbol to be absent, with separate patterns for Darwin and non-Darwin targets.
