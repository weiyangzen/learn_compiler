## `sources/binutils-gdb/libdecnumber/bid/bid2dpd_dpd2bid.h`
Purpose: static lookup data for BID<->DPD decimal encoding conversion and reciprocal-based scaling. This is table-driven infrastructure, not executable logic.

Important symbols/configuration:
- `reciprocals10_128`, `recip_scale`: 128-bit reciprocal constants and associated binary scaling for division by powers of 10.
- `short_recip_scale`, `reciprocals10_64`: smaller reciprocal tables for shorter paths.
- `d2b`, `d2b2`, `d2b3`, `d2b4`, `d2b5`, `d2b6`: DPD digit-group to binary-coded decimal-like numeric expansions at increasing decimal place offsets.
- `b2d`, `b2d2`, `b2d3`, `b2d4`, `b2d5`: inverse mappings from encoded binary digit groups back to packed DPD fragments, with left shifts pre-applied for placement.

Dependencies:
- Relies on typedefs like `UINT64`, `UINT128`, `unsigned long long` from surrounding libdecnumber headers.
- Consumed by BID/DPD conversion code via direct indexing.

Integration role:
- Central performance mechanism for decimal conversion routines: avoids repeated arithmetic/bit-manipulation by using precomputed tables.
- Pre-shifted variants (`b2d2`...`b2d5`, `d2b2`...`d2b6`) suggest assembly of multi-declet values without runtime multiply/shift overhead.

Risks:
- Extremely correctness-sensitive: one wrong constant silently corrupts decimal encoding.
- Large static tables increase object size and make review difficult.
- Assumes callers use correct index ranges and matching endian/layout expectations.

Study notes:
- Read this alongside visible wrapper functions in `decimal{32,64,128}.c` and `bid-dpd.h` to see where BID/DPD conversion enters.
- The table family naming is the main guide: `d2b*` is DPD-to-BID-oriented expansion, `b2d*` is BID-to-DPD-oriented packing.

## `sources/binutils-gdb/libdecnumber/bid/decimal128.c`
Purpose: BID-flavored `decimal128` API layer built on top of the DPD implementation, adding DPD<->BID conversion and host/IEEE byte-order normalization.

Important symbols/configuration:
- Macro renaming before including `dpd/decimal128.c` creates private entry points like `__dpd128FromNumber`.
- Public functions implemented here: `decimal128FromNumber`, `decimal128ToNumber`, `decimal128ToString`, `decimal128ToEngString`, `decimal128FromString`.
- `IN_LIBGCC2` optionally remaps exported symbol names to `__decimal128*`.
- Uses conversion helpers `__host_to_ieee_128`, `__ieee_to_host_128`, `_dpd_to_bid128`, `_bid_to_dpd128`.

Dependencies:
- Directly includes `dpd/decimal128.c` for baseline DPD behavior.
- Includes `bid-dpd.h` for conversion helpers.
- Uses `decContext`, `decNumber`, `decContextDefault`, `decNumberFromString`, `decNumberToString`, `decNumberToEngString`, `decContextSetStatus`.

Integration role:
- Bridges the generic decimal number engine and the BID storage format expected by libgcc/binutils consumers.
- Converts through `_Decimal128` in a union because `decimal128` and `_Decimal128` are distinct C types but share bit-level payloads.

Risks:
- Endianness handling is subtle: comments note DPD routines return big-endian while BID helpers expect host-endian.
- Type punning is done through a union; this is intentional ABI glue, but tightly coupled to compiler/runtime expectations for `_Decimal128`.
- Error propagation is limited to `decContext` status forwarding from string parsing/conversion.

Study notes:
- The conversion flow is: DPD encode/decode -> normalize to host byte order -> BID transform -> normalize back to IEEE storage order.
- `decimal128ToString` and `decimal128ToEngString` always round-trip through `decNumber`, so string formatting is not BID-specific.

## `sources/binutils-gdb/libdecnumber/bid/decimal128.h`
Purpose: BID-side header shim for `decimal128` that reuses the DPD declaration header verbatim.

Important symbols/configuration:
- Single include: `#include "dpd/decimal128.h"`.

Dependencies:
- Entire API surface is inherited from the DPD header.

Integration role:
- Keeps BID and DPD frontends sharing the same type/function declarations while implementations diverge in `.c` files.

Risks:
- Any BID-specific declaration needs must be satisfied elsewhere; this file adds nothing locally.

Study notes:
- The BID/DPD distinction here is implementation-level, not interface-level.

## `sources/binutils-gdb/libdecnumber/bid/decimal128Local.h`
Purpose: local/private header shim for BID `decimal128`, forwarding to the DPD local header.

Important symbols/configuration:
- Single include: `#include "dpd/decimal128Local.h"`.

Dependencies:
- Whatever internal macros/types the DPD local header defines.

Integration role:
- Preserves directory-local include paths for BID code while reusing DPD internals.

Risks:
- BID-specific local behavior cannot be expressed here; this is purely an alias layer.

Study notes:
- Presence of a separate `Local` header suggests internal helpers/macros are split from public declarations upstream.

## `sources/binutils-gdb/libdecnumber/bid/decimal128Symbols.h`
Purpose: symbol-header shim for BID `decimal128`, forwarding to DPD symbol definitions.

Important symbols/configuration:
- Single include: `#include "dpd/decimal128Symbols.h"`.

Dependencies:
- DPD symbol remapping/export machinery.

Integration role:
- Keeps symbol naming/control unified across BID and DPD variants.

Risks:
- If BID ever needed different exported symbol policy, this forwarding header would be insufficient.

Study notes:
- This is part of the repository’s “same declarations, different encoding backend” pattern.

## `sources/binutils-gdb/libdecnumber/bid/decimal32.c`
Purpose: BID-flavored `decimal32` API wrapper mirroring the `decimal128` pattern for 32-bit decimal floating point.

Important symbols/configuration:
- Includes `dpd/decimal32.c` under temporary macro-renamed entry points like `__dpd32FromNumber`.
- Implements `decimal32FromNumber`, `decimal32ToNumber`, `decimal32ToString`, `decimal32ToEngString`, `decimal32FromString`.
- `IN_LIBGCC2` changes exported names to `__decimal32*`.
- Uses `_dpd_to_bid32`, `_bid_to_dpd32`, `__host_to_ieee_32`, `__ieee_to_host_32`.

Dependencies:
- `bid-dpd.h`, DPD implementation, and decNumber/decContext APIs.

Integration role:
- Converts between generic `decNumber` and BID-encoded `decimal32` values used by runtime code.

Risks:
- Same endian/representation sensitivity as `decimal128.c`, though simpler because 32-bit host/IEEE copies are direct.
- Conversion correctness depends on `_Decimal32` layout matching runtime expectations.

Study notes:
- Structure is intentionally template-like across 32/64/128; differences are mostly helper names and context initializer (`DEC_INIT_DECIMAL32`).

## `sources/binutils-gdb/libdecnumber/bid/decimal32.h`
Purpose: BID `decimal32` public header shim.

Important symbols/configuration:
- Single include: `#include "dpd/decimal32.h"`.

Dependencies:
- DPD declarations.

Integration role:
- Exposes the shared `decimal32` interface independent of storage encoding backend.

Risks:
- No BID-specific declarations live here.

Study notes:
- Mirrors `decimal128.h` and `decimal64.h`.

## `sources/binutils-gdb/libdecnumber/bid/decimal32Symbols.h`
Purpose: BID `decimal32` symbol shim.

Important symbols/configuration:
- Single include: `#include "dpd/decimal32Symbols.h"`.

Dependencies:
- DPD symbol control header.

Integration role:
- Aligns BID `decimal32` symbol exposure with the DPD variant.

Risks:
- Pure forwarding layer; no local safeguards.

Study notes:
- Another instance of the shared-header pattern.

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

## `sources/binutils-gdb/libdecnumber/bid/decimal64.h`
Purpose: BID `decimal64` public header shim.

Important symbols/configuration:
- Single include: `#include "dpd/decimal64.h"`.

Dependencies:
- DPD public declarations.

Integration role:
- Shared API surface for DPD and BID backends.

Risks:
- No local specialization.

Study notes:
- Part of the minimal-wrapper header set.

## `sources/binutils-gdb/libdecnumber/bid/decimal64Symbols.h`
Purpose: BID `decimal64` symbol shim.

Important symbols/configuration:
- Single include: `#include "dpd/decimal64Symbols.h"`.

Dependencies:
- DPD symbol definitions.

Integration role:
- Keeps exported/internal symbol policy synchronized with DPD `decimal64`.

Risks:
- None beyond being a thin alias.

Study notes:
- Completes the 64-bit wrapper trio: API, symbols, implementation.

## `sources/binutils-gdb/libdecnumber/bid/host-ieee128.c`
Purpose: host/IEEE byte-layout conversion helpers for 128-bit decimal values, specifically handling host word endianness differences.

Important symbols/configuration:
- `__host_to_ieee_128`
- `__ieee_to_host_128`
- Conditional on `WORDS_BIGENDIAN` from `dconfig.h`.

Dependencies:
- `string.h` for `memcpy`.
- `dconfig.h`, `bid-dpd.h`, `decimal128.h`.

Integration role:
- Required by `decimal128.c` because BID/DPD conversion logic assumes the two 64-bit halves are in little-endian order.
- Acts as ABI glue between `_Decimal128` host representation and `decimal128` storage bytes.

Risks:
- The big-endian branch swaps only the two 64-bit halves, so correctness assumes per-half byte order is already suitable.
- Any mismatch between compiler `_Decimal128` layout and this assumption would break conversions.

Study notes:
- This file contains the clearest explicit documentation of the endian assumption behind the conversion layer.

## `sources/binutils-gdb/libdecnumber/bid/host-ieee32.c`
Purpose: trivial host/IEEE copy helpers for 32-bit decimal values.

Important symbols/configuration:
- `__host_to_ieee_32`
- `__ieee_to_host_32`

Dependencies:
- `string.h`, `bid-dpd.h`, `decimal32.h`.

Integration role:
- Provides the same helper interface used by wrapper code, but for 32-bit values no endian shuffling is needed beyond raw byte copy.

Risks:
- Assumes `_Decimal32` and `decimal32` are layout-compatible at the byte level.

Study notes:
- The comments are broader than the implementation; the actual logic is just `memcpy` both ways.

## `sources/binutils-gdb/libdecnumber/bid/host-ieee64.c`
Purpose: trivial host/IEEE copy helpers for 64-bit decimal values.

Important symbols/configuration:
- `__host_to_ieee_64`
- `__ieee_to_host_64`

Dependencies:
- `string.h`, `bid-dpd.h`, `decimal64.h`.

Integration role:
- Supplies the normalization hooks expected by `decimal64.c`; unlike 128-bit, no explicit word swap logic is present.

Risks:
- Same assumption as 32-bit: `_Decimal64` and `decimal64` must be byte-compatible for direct copy.

Study notes:
- The symmetry with `host-ieee32.c` highlights that only 128-bit representation needs special host-endian handling in visible code.

## `sources/binutils-gdb/libdecnumber/config.in`
Purpose: autoconf template for generated configuration headers used by libdecnumber.

Important symbols/configuration:
- Feature-test macros for standard headers: `HAVE_CTYPE_H`, `HAVE_STDINT_H`, `HAVE_STRING_H`, etc.
- Size macros: `SIZEOF_CHAR`, `SIZEOF_INT`, `SIZEOF_LONG`, `SIZEOF_SHORT`, `SIZEOF_VOID_P`.
- Package metadata placeholders: `PACKAGE_*`.
- Endianness macro setup: `WORDS_BIGENDIAN`, with Apple universal-build special case.
- Compatibility fallbacks: `const`, `off_t`.

Dependencies:
- Generated from `configure.ac` via `autoheader`; intended to become a concrete config header during build.

Integration role:
- Feeds platform properties into low-level code such as `host-ieee128.c`, where `WORDS_BIGENDIAN` changes binary layout handling.

Risks:
- Incorrect generated values would cause silent ABI and serialization bugs, especially around endianness and type sizes.
- Apple universal logic shows platform-specific complexity around detecting endianness correctly.

Study notes:
- Among visible files, `WORDS_BIGENDIAN` is the most directly relevant macro because it changes decimal128 conversion behavior.
