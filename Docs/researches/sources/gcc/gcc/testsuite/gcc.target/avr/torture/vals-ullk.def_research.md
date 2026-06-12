# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/vals-ullk.def

## Purpose
This definition fragment supplies literal test vectors through repeated macro invocations so adjacent AVR torture cases can instantiate a shared matrix of constants without duplicating the table in each translation unit.

## Important APIs/Data Structures
- Macro protocol: the includer is expected to define `VAL` before expanding this table.

## Control Flow
There is no standalone execution path. The includer defines a macro such as `VAL(...)`, re-includes this fragment, and receives one expansion per constant row, so control flow is entirely delegated to the consumer test.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `avr` target backend selected by the path.

## Integration Points
The fragment integrates by inclusion: another test source provides the controlling macro definitions, pulls this file in one or more times, and converts the rows into executable or compile-time assertions.

## Risks
AVR address-space handling, `__progmem__` placement, linker symbol aliases, and tiny-core conditionals. Because the fragment has no standalone semantics, misuse by includers can silently invalidate the intended coverage.

## Test/Build Signals
The main signal is whether the translation unit compiles or assembles successfully under the declared target options.
