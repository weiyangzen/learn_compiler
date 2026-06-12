# Research: sources/gcc/libdecnumber/bid/decimal32.c

## Purpose
This file wraps the shared DPD decimal32 implementation so the externally visible `decimal32` operations store and consume BID-encoded values while reusing the common parsing and formatting logic.

## Important APIs/Data Structures
The exported functions are `decimal32FromString`, `decimal32ToString`, `decimal32ToEngString`, `decimal32FromNumber`, and `decimal32ToNumber`, with alternate `__decimal32*` names under `IN_LIBGCC2`. The critical local data structure is a union of `_Decimal32` and `decimal32`, used for bit reinterpretation during host-order and encoding conversions. The wrapper also depends on `__host_to_ieee_32`, `__ieee_to_host_32`, `_dpd_to_bid32`, and `_bid_to_dpd32`.

## Control Flow
The file first maps the common API names onto `__dpd32*`, includes `dpd/decimal32.c`, then undefines those aliases and defines BID-facing wrappers. `decimal32FromNumber` calls the DPD producer, converts the result from the DPD storage format into host order, runs `_dpd_to_bid32`, then writes the BID representation back into `decimal32`. `decimal32ToNumber` reverses the path before invoking `__dpd32ToNumber`. String conversion functions use `decNumber` as the intermediate representation.

## Dependencies
The visible dependencies are `dpd/decimal32.c`, `bid-dpd.h`, and the host bridge routines from `host-ieee32.c`. Through the included DPD implementation, the file also relies on `decContext` and `decNumber` services for parsing, formatting, rounding-mode selection, and status propagation.

## Integration Points
`Makefile.in` can select this file as the implementation of the common `decimal32.o` object when `enable_decimal_float` points at `bid`. The wrapper sits between the shared DPD algorithms, the core BID/DPD converter, and the host compiler's `_Decimal32` storage model.

## Risks
The approach depends on exact bit-layout compatibility between `_Decimal32` and `decimal32` after the host/IEEE copy steps. Comments note that `__dpd32FromNumber` returns big-endian storage whereas `_dpd_to_bid32` expects host-endian input, so any mismatch in those assumptions would corrupt results. The `.c` inclusion pattern also couples this file tightly to the symbol names used by the shared DPD implementation.

## Test/Build Signals
`Makefile.in` declares this file, `decimal32.h`, and `decimal32Symbols.h` as direct inputs to the selected `decimal32.o` build. The file contains no self-tests; practical validation comes from successful compilation and from round-tripping string or `decNumber` conversions through the BID backend.
