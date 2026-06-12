# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/direct-move.h

## Purpose
This file is a GCC testsuite header fixture named `direct-move.h` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. It is not executed standalone; sibling test sources include it and supply the final harness expectations. It acts as a reusable direct-move harness, so the included `.c` wrappers vary register-class constraints while this header supplies the shared copy/check logic. The visible callable surface is copy, load_gpr, load_fpr, load_altivec, load_vsx, load_gpr_to_vsx, load_vsx_to_gpr, test_value, main.

## Important APIs/data structures
- Function definitions in the file: copy, load_gpr, load_fpr, load_altivec, load_vsx, load_gpr_to_vsx, load_vsx_to_gpr, test_value, main.
- External symbols referenced or redeclared: abort.
- User-defined data structures and aliases: structs test_struct.
- GCC attributes that influence semantics or optimization: __noinline__.

## Control flow
- The header contributes helper declarations, shared arrays, or reusable function bodies that are pulled into sibling tests rather than driven directly by DejaGnu.
- Observable flow-shaping constructs in the raw source include 8 `for` loop(s), 1 `if` condition(s), 1 `return` site(s).
- Named function entry points participating directly in this flow are copy, load_gpr, load_fpr, load_altivec, load_vsx, load_gpr_to_vsx, load_vsx_to_gpr, test_value, main.

## Dependencies
- This helper header has no standalone `dg-do` contract; target gating is inherited from includers, while local assumptions resolve to effective-target requirements such as none.
- Source-level include dependencies: <math.h>, <string.h>, <stdlib.h>.
- Local macro definitions that shape the testcase: VSX_REG_ATTR.
- Attribute parsing or optimization decisions depend on GCC honoring: __noinline__.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- GCC attribute or pragma processing participates directly in the contract via __noinline__.
- Direct-move tests also integrate inline assembly constraints with GCC register allocation, because the artificial `asm` operands force values through particular register classes before the copy is validated.

## Risks
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- As a shared header fixture, one edit can fan out into several sibling failures, while the header itself provides no standalone signal until another file includes it.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation, assembly, linking, or execution under the requested target/options, with little extra post-processing in the harness.
