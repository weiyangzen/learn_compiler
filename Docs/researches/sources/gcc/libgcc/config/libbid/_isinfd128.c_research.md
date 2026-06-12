# Research: sources/gcc/libgcc/config/libbid/_isinfd128.c

## Purpose
This file implements the decimal infinity predicate helper for _Decimal128.

## Important APIs/Data Structures
The exported function calls `__bid128_isInf` after decoding the public decimal scalar through the local decimal union, using the decimal128 payload directly.

## Control Flow
The control path is one-step predicate evaluation: unpack the decimal value, convert width if needed, call `__bid128_isInf`, and return the resulting integer status unchanged.

## Dependencies
Depends on the common libbid headers and on the BID predicate helper that understands the chosen decimal encoding width.

## Integration Points
These helpers integrate compiler-generated decimal classification operations with the BID runtime.

## Risks
The local wrapper is simple; the main risk is choosing a helper from the wrong width domain or changing the promotion rule for decimal32 without updating classification behavior.

## Test/Build Signals
Build signals are straightforward compilation and symbol export. Runtime signals are correct recognition of decimal infinities without misclassifying NaNs or finite extremes.
