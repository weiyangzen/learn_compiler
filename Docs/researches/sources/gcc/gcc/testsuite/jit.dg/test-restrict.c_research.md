# Research: sources/gcc/gcc/testsuite/jit.dg/test-restrict.c
## Purpose
Companion to `test-restrict-attribute.c`, verifying restrict-qualified pointer types and their impact on optimized assembly.

## Important APIs/Data Structures
Uses `gcc_jit_type_get_restrict` to build restrict-qualified pointer parameters for exported function `t`, then emits two pointer-dereference updates using `gcc_jit_block_add_assignment_op`.

## Control Flow
`set_options` forces `-O3`. `create_code` emits a void function that performs `*a += *c;` and `*b += *c;` through restrict-qualified pointers. No runtime verifier is provided; the test compiles to assembler.

## Dependencies
Depends on `libgccjit.h` and `harness.h`, with `x86_64` targeting and compile-to-file mode.

## Integration Points
This covers the same optimizer-facing restrict path as the attribute variant, but with slightly different expected assembler text in dejagnu patterns.

## Risks
Restrict metadata can be ignored or normalized away, changing generated assembly. Because no runtime call is made, this test is primarily about backend code shape.

## Test/Build Signals
The assembler file must exist and contain the expected pair of `addl` instructions using `%rdi` and `%rsi` destinations.
