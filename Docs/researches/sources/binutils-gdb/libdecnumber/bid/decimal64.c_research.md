# Research: sources/binutils-gdb/libdecnumber/bid/decimal64.c

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/decimal64.c`
Purpose: BID-flavored `decimal64` wrapper, parallel to the 32-bit and 128-bit implementations.

Important symbols/configuration:
- Renames and includes `dpd/decimal64.c` to obtain `__dpd64*` internals.
- Defines `decimal64FromNumber`, `decimal64ToNumber`, `decimal64ToString`, `decimal64ToEngString`, `decimal64FromString`.
- `IN_LIBGCC2` optionally rewrites exported symbol names.
- Uses `_dpd_to_bid64`, `_bid_to_dpd64`, `__host_to_ieee_64`, `__ieee_to_host_64`.

Dependencies:
- `bid-dpd.h`, DPD implementation, and decNumber parsing/formatting/context helpers.

Integration role:
- Runtime bridge between generic decimal arithmetic representation and BID `decimal64` ABI/storage.

Risks:
- Same conversion-chain fragility as the other sizes.
- `decimal64FromString` only copies status bits back to caller; callers must inspect `decContext`.

Study notes:
- Useful as the midpoint example: unlike 128-bit it has no half-word swap helper, unlike 32-bit it still exercises 64-bit binary conversion paths.
