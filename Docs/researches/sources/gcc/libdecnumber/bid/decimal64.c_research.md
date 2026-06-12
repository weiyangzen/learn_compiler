# Research: sources/gcc/libdecnumber/bid/decimal64.c

## Purpose
This file provides the BID-backed `decimal64` API by reusing the shared DPD decimal64 implementation and inserting explicit DPD↔BID conversion at the representation boundary.

## Important APIs/Data Structures
The file exports `decimal64FromString`, `decimal64ToString`, `decimal64ToEngString`, `decimal64FromNumber`, and `decimal64ToNumber`, with `IN_LIBGCC2`-guarded alternate symbol names. The important local data structure is the union of `_Decimal64` and `decimal64`, which allows bytewise re-interpretation after host-order conversion. The wrapper uses `__host_to_ieee_64`, `__ieee_to_host_64`, `_dpd_to_bid64`, and `_bid_to_dpd64`.

## Control Flow
Like the 32-bit and 128-bit wrappers, the file first aliases names to `__dpd64*`, includes `dpd/decimal64.c`, then restores the public `decimal64*` entry points as BID-aware wrappers. `decimal64FromNumber` runs the DPD producer, converts into host order, applies `_dpd_to_bid64`, then stores the result back through the host bridge. `decimal64ToNumber` does the inverse before calling the shared DPD-to-`decNumber` routine. String functions translate through `decNumber`.

## Dependencies
The file depends directly on `dpd/decimal64.c`, `bid-dpd.h`, and the host conversion declarations implemented in `host-ieee64.c`. Through the included DPD implementation it also relies on `decContext` and `decNumber` facilities.

## Integration Points
`Makefile.in` can select this file as the source for the common `decimal64.o` object. It therefore acts as the BID-specific adapter between GCC's decimal runtime API, the DPD implementation layer, the converter core, and the host compiler's `_Decimal64` storage.

## Risks
The wrapper assumes the DPD implementation returns a big-endian storage layout and that `_dpd_to_bid64` expects host-endian input, so host-order mistakes would be subtle and damaging. The union reinterpretation model also assumes no padding or ABI mismatch between `_Decimal64` and `decimal64` after the byte copy. As with the other wrappers, the textual `.c` inclusion pattern is fragile if symbol names drift.

## Test/Build Signals
`Makefile.in` declares this file and its local headers as direct dependencies for the `decimal64.o` build. No dedicated tests are present here, so confidence depends on compilation success and downstream conversion tests exercising the BID path.
