# Research: sources/gcc/libffi/testsuite/libffi.call/promotion.c

## Purpose
Systematic integer-promotion test. It checks that signed and unsigned small integer arguments are promoted and interpreted correctly across a large range of values.

## Important APIs/Data Structures
- Target `promotion(signed char, signed short, unsigned char, unsigned short) -> int`.
- Nested loops iterate across ranges of `sc`, `ss`, `uc`, and `us`.
- `unsigned long ul` counts how many combinations ran.

## Control Flow
- Prepares a four-argument CIF returning `sint`.
- Iterates through hundreds of value combinations, calling `promotion` via `ffi_call` each time.
- Checks that the ffi result matches the C expression using the current promoted operands, then prints the total count.

## Dependencies
- `ffitest.h`.

## Integration Points
- Complements `negint.c` and `many2.c` by covering promotion semantics rather than just raw bit transport.
- Particularly relevant to language bindings that rely on C default promotions.

## Risks
- The test is longer-running than most small files here because of the nested loops.
- It still covers only one specific combination of signed and unsigned widths.

## Test/Build Signals
- Final stdout includes `<count> promotion tests run`.
- Repeated `ffi_call` over many combinations makes this stronger than a single-value spot check.
