# Research: sources/gcc/libga68/ga68-math.c

## Purpose
This file assembles the actual `floor`, `floorf`, and `floorl` runtime symbols for `libga68` by reusing the template implementation in `floor.c`.

## Important APIs/Data Structures
Its effective APIs are the three exported math entry points produced by repeated inclusion of `floor.c` under `USE_LONG_DOUBLE`, `USE_FLOAT`, and the default `double` configuration. There are no runtime data structures in this file itself.

## Control Flow
There is no dynamic control flow beyond the included functions. The file’s compile-time flow is the important part: define a precision-selection macro, include `floor.c`, undefine, and repeat.

## Dependencies
It depends entirely on `floor.c` being a safe multi-include template and on the compiler accepting repeated inclusion that generates distinct symbols. It intentionally avoids linking against `libm`.

## Integration Points
These symbols become the math portion of `libga68.so` and are available to generated Algol 68 programs that need floor operations. The file is also the reason `floor.c` itself is not meant to be built as an independent object.

## Risks
Template inclusion means symbol generation is easy to break with small macro mistakes. If future runtime math grows beyond `floor*`, this include-based style can become harder to maintain than explicit translation units.

## Test/Build Signals
A correct build exports all three `floor*` variants from one source file without a `libm` dependency. Useful test signals are link success without `-lm` and runtime parity between the three precision variants on representative positive, negative, and integral inputs.
