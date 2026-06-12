# Research: sources/gcc/gcc/testsuite/gcc.target/pru/regio.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/pru/regio.c` is a compile-only `pru` regression that locks down PRU `__regio_symbol` register I/O declarations and access lowering. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: test_r30_w_const, test_r31_w_zext_qi, test_r31_w_zext_hi, test_r31_w, test_r30_r, test_r30_rw, test_r31_rw.

## Control flow
The file contains 7 function definition(s), 0 loop(s), 0 branch site(s), and 1 `return` statement(s). Observable success is checked externally through scan patterns such as mov\\tr30, r\[012\]\[0-9\]?, mov\\tr31, r14.b0, mov\\tr31, r14.w0, mov\\tr31, r14, and 4 more.

## Dependencies
Direct includes: "regio.h". Primary compiler flags: -Os.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. It also integrates with sibling tests through local headers such as "regio.h", which provide shared declarations or helper fixtures. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -Os. `dg-final` assertions: 9 total. Representative scan patterns: mov\\tr30, r\[012\]\[0-9\]?, mov\\tr31, r14.b0, mov\\tr31, r14.w0, mov\\tr31, r14, mov\\tr14, r30, mov\\tr\[012\]\[0-9\]?, r30, and 2 more.
