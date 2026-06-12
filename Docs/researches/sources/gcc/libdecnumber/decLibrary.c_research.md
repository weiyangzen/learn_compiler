# Research: sources/gcc/libdecnumber/decLibrary.c

## Purpose
`decLibrary.c` provides small runtime helper functions that adapt host decimal floating-point values to libdecnumber’s internal IEEE decimal representations so library predicates can operate on them. In the visible code, its concrete responsibility is infinity detection for `_Decimal32`, `_Decimal64`, and `_Decimal128`.

## Important APIs/Data Structures
The exported functions are `isinfd32`, `isinfd64`, and `isinfd128`. Each accepts a host decimal floating-point value and returns a nonzero result if the converted value is infinite. The file also declares helper entry points `__host_to_ieee_32`, `__host_to_ieee_64`, and `__host_to_ieee_128`, plus `__dec_byte_swap`.

The important transient data structures are `decNumber` and the format-specific containers `decimal32`, `decimal64`, and `decimal128`. Each function allocates one fixed-size decimal container and one `decNumber` on the stack.

## Control Flow
All three public functions follow the same control path:

1. Receive a host `_Decimal*` value.
2. Convert it into the corresponding IEEE interchange container using `__host_to_ieee_*`.
3. Convert the interchange form into a generic `decNumber` with `decimal*ToNumber`.
4. Return the result of `decNumberIsInfinite(&dn)`.

This means the file acts as an adapter layer, not as a direct bit-pattern inspector. The declared `__dec_byte_swap` helper is not used in the visible code, implying other parts of the file family or future expansions may need endian support.

## Dependencies
The file depends on `dconfig.h`, `decContext.h`, `decimal128.h`, `decimal64.h`, and `decimal32.h`. Its runtime logic also depends on the availability of `decNumber`, `decimal*ToNumber`, and `decNumberIsInfinite`, even though those declarations come indirectly through the included decimal headers rather than being defined locally.

## Integration Points
This source bridges language-level decimal floating types (`_Decimal32`, `_Decimal64`, `_Decimal128`) with libdecnumber’s internal decimal representation stack. It is therefore an integration point between compiler-supported decimal types, IEEE interchange format containers, and the generic decNumber predicate layer.

## Risks
Correctness depends on the `__host_to_ieee_*` helpers faithfully normalizing host format into the expected IEEE encoding. If the host decimal ABI or endianness handling is wrong, infinity detection will fail indirectly. The implementation also does a full conversion through `decNumber` for a simple predicate, which is easy to reason about but may be more expensive than direct bit inspection.

## Test/Build Signals
The narrow API surface suggests targeted runtime support rather than a general utility library. Good validation would include positive and negative infinity cases for all three host decimal types, as well as finite and NaN cases to ensure the predicate path does not overmatch. The presence of `_Decimal*` types is also a build signal that this unit expects compiler support for decimal floating-point extensions.
