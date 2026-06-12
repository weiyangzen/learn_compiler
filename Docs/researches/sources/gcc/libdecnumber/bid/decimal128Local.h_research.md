# Research: sources/gcc/libdecnumber/bid/decimal128Local.h

## Purpose
This header is a local forwarding stub for decimal128 internals. It redirects BID-side local includes to the DPD implementation's `decimal128Local.h`.

## Important APIs/Data Structures
The file contains only `#include "dpd/decimal128Local.h"`. There are no directly declared APIs or data structures in the listed file; its value is in preserving include-path compatibility for code that expects a local `decimal128Local.h`.

## Control Flow
There is no runtime or compile-time branching beyond the single preprocessor include.

## Dependencies
The file depends solely on `dpd/decimal128Local.h`. `Makefile.in` explicitly includes this file in the `decimal128.o` dependency list, which makes it part of the tracked local-header surface for the selected decimal128 backend.

## Integration Points
It integrates the BID directory with the shared decimal128 implementation by making local internal-header references resolve without duplicating content. That is important because `decimal128.c` is built from a directory chosen by `enable_decimal_float`, but the build rules still expect a local header path.

## Risks
As an indirection stub, it can mask ownership of internal declarations and make include graphs harder to reason about. If the shared DPD local header changes in a way that no longer matches BID wrapper assumptions, this file will not provide any adaptation layer.

## Test/Build Signals
The explicit dependency from `Makefile.in` means this header participates in incremental rebuilds of `decimal128.o`. Failures would appear as compile-time breakage in included internals rather than as separate test results.
