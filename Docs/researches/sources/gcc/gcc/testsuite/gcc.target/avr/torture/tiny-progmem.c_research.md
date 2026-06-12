# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/tiny-progmem.c

## Purpose
This target-specific runtime regression test executes a small program, compares target-sensitive results against constants, and aborts if code generation or builtin semantics regress.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_abort, __builtin_memcpy`.
- Defined functions/entry points: `get_addr_1, get_addr_x, test_1, test_2, test_3, test_4, test_5, get_pmSTR, and 3 more`.
- Local macros used to shape the test: `PM, PSTR, NI`.
- Harness mode: `run` with options `"-Wl,--defsym,test6_xdata=0"`.

## Control Flow
Execution enters `main`, initializes the target-specific values or builtin operands, evaluates the operation under test, and calls `abort()` on any mismatch before returning success. Auxiliary flow stays local to `get_addr_1, get_addr_x, test_1, test_2, test_3, test_4, and 5 more`.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `avr` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_abort, __builtin_memcpy.

## Integration Points
The case feeds the AVR backend and DejaGnu target harness, exercising Harvard-memory quirks and AVR-specific code generation.

## Risks
AVR address-space handling, `__progmem__` placement, linker symbol aliases, and tiny-core conditionals. Runtime checks are narrow and constant-driven, so they may miss nearby corner cases even when this specific path stays green.

## Test/Build Signals
DejaGnu requests `run`. Key options are `"-Wl,--defsym,test6_xdata=0"`. At runtime, explicit `abort()` calls mark semantic regressions.
