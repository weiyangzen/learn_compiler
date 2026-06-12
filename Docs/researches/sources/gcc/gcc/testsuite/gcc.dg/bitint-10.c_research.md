# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-10.c

## Purpose
Documents the current unsupported state of `_Decimal64` and `_BitInt(129)` conversions. The source intentionally performs both assignment directions so GCC reaches the unsupported-conversion path.

## Important APIs/Data Structures
Single function `foo(_BitInt(129) *x, _Decimal64 *y)` with `x[0] = y[0]` and `y[1] = x[1]`. The `dg-prune-output` directive is part of the observable behavior because it filters the known unsupported-conversion wording.

## Control Flow
The file is straight-line and compile-only: one store in each direction with no runtime behavior.

## Dependencies
Requires targets with both `bitint` and decimal floating point (`dfp`) support, plus `-O2 -std=c23 -pedantic-errors`.

## Integration Points
Exercises semantic analysis and diagnostic routing for conversions between decimal floating types and wide `_BitInt` values.

## Risks
If conversion support changes, this test will need revision because it currently assumes rejection. The prune rule also means wording drift can affect whether the harness sees the intended message.

## Test/Build Signals
Compile-only signal. Success means GCC reports the unsupported conversion path without unrelated failures.
