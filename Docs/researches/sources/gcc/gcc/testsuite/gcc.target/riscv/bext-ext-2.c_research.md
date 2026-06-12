# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/bext-ext-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/bext-ext-2.c` is a compile-only `riscv` regression that locks down RISC-V bit-manipulation instruction selection. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: bitmap_bit_p. File-scope objects or declarations used as fixtures: obstack, bitmap_head_def. Typedefs present: bitmap, BITMAP_WORD, elements, next. Named structs/unions/enums: obstack, bitmap_head_def, _obstack_chunk, bitmap_obstack, bitmap_element_def.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 1 branch site(s), and 2 `return` statement(s). Observable success is checked externally through scan patterns such as bext\t, slr\t, andi\t.

## Dependencies
Primary compiler flags: -march=rv64gcb -mabi=lp64. Skip conditions narrow supported environments: /* { dg-skip-if "" { *-*-* } { "-O0" } } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64gcb -mabi=lp64. `dg-final` assertions: 3 total. Representative scan patterns: bext\t, slr\t, andi\t. Additional harness gates: 1 directive(s).
