# Research: sources/gcc/gcc/testsuite/jit.dg/test-register-variable.c
## Purpose
Checks that libgccjit can assign explicit register names to a global and a local variable and preserve those bindings in emitted assembly.

## Important APIs/Data Structures
Uses exported global `global_variable`, local `variable` inside generated `main`, and the APIs `gcc_jit_lvalue_set_register_name`, `gcc_jit_block_add_assignment`, and compile-to-assembler harness mode.

## Control Flow
`create_code` creates integer global `global_variable` and binds it to `r13`, creates exported `main`, creates local `variable` bound to `r12`, assigns `1` and `2` into the local and global respectively, and returns the local. There is no runtime verifier.

## Dependencies
Depends on `libgccjit.h` and `harness.h`; target is restricted to `x86_64`.

## Integration Points
This is backend-facing metadata coverage for register variables, observable only in final assembly.

## Risks
Explicit register assignment is target-specific and easy for backends to ignore or rewrite. The test depends on exact register names appearing in generated instructions.

## Test/Build Signals
The assembler file must be created and must contain moves into `%r12d` and `%r13d`.
