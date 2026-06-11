## `sources/binutils-gdb/libdecnumber/decContext.h`
- Purpose: defines `decContext`, the central execution context for decNumber operations: precision, exponent bounds, rounding mode, traps, and sticky status flags.
- Important symbols/config: `enum rounding`; `struct decContext`; range macros like `DEC_MAX_DIGITS`, `DEC_MIN_EMIN`; status/trap flags such as `DEC_Inexact`, `DEC_Overflow`, `DEC_Invalid_operation`; grouped masks like `DEC_Errors`, `DEC_Information`; init presets `DEC_INIT_DECIMAL32/64/128`.
- Configuration switches: `DECEXTFLAG` changes status-flag layout between extended and IEEE-only mode; `DECSUBSET` conditionally adds subset arithmetic support and `extended`/`DEC_Lost_digits`.
- Dependencies: `gstdint.h`, `stdio.h`, `signal.h`, and `decContextSymbols.h`; function declarations imply a companion implementation elsewhere.
- Integration role: shared public ABI surface for all decimal types and arithmetic helpers; every operation that signals, rounds, clamps, or checks exponent limits depends on this contract.
- Risks: compile-time flag mismatches across translation units would change struct layout/flag values; comments note callers must keep fields valid, so malformed user-initialized contexts can silently break semantics.
- Study notes: distinguish `status` from `traps`; study grouped masks to understand which conditions are informational vs error-producing; note this header treats fixed-size decimal formats as still context-driven for generic helpers.

## `sources/binutils-gdb/libdecnumber/decContextSymbols.h`
- Purpose: symbol remapping layer for libgcc builds.
- Important symbols/config: under `IN_LIBGCC2`, public names like `decContextDefault` and tables like `DECPOWERS` are macro-renamed to internal `__dec...` symbols.
- Dependencies: only the preprocessor; included from `decContext.h`.
- Integration role: avoids symbol collisions and exposes libgcc-private names without changing source call sites.
- Risks: only partial API coverage is remapped here; missing remaps would create inconsistent linkage behavior between normal builds and `IN_LIBGCC2`.
- Study notes: this file is part of ABI/toolchain packaging rather than arithmetic logic.

## `sources/binutils-gdb/libdecnumber/decDPD.h`
- Purpose: provides precomputed lookup tables for decimal digit conversions between BCD, binary, character, and Densely Packed Decimal encodings.
- Important symbols/config: table families `BCD2DPD`, `BIN2DPD`, `DPD2BCD`, `DPD2BIN`, `DPD2BINK`, `DPD2BINM`, `BIN2CHAR`, `BIN2BCD8`, `DPD2BCD8`; each is emitted only when its `DEC_*` selector macro is defined to `1`.
- Configuration model: inclusion is opt-in per table (`#define DEC_BCD2DPD 1` before including) to limit object size; generated once per table via include guards like `DECBCD2DPD`.
- Dependencies: `decDPDSymbols.h`; standard integer typedefs must already be available in includers.
- Integration role: core binary-tooling/performance infrastructure for fixed-format decimal packing/unpacking; likely used by decimal32/64/128 encode/decode codepaths to avoid bit-by-bit conversion.
- Risks: huge static data footprint if many tables are enabled; correctness fully depends on generator output because the file is auto-generated and not human-reviewable in practice; inclusion order matters because selector macros must be set before include.
- Study notes: `BIN2CHAR`/`BIN2BCD8` store a length byte plus three digits, optimized for fixed-width moves; `DPD2BINK` and `DPD2BINM` pre-scale decoded values by `1000` and `1E+6`, hinting at multi-declet assembly logic elsewhere.

## `sources/binutils-gdb/libdecnumber/decDPDSymbols.h`
- Purpose: libgcc symbol-renaming header for the DPD conversion tables.
- Important symbols/config: under `IN_LIBGCC2`, table names such as `BCD2DPD`, `BIN2CHAR`, `DPD2BINM` are macro-mapped to `__dec...` internals.
- Dependencies: preprocessor-only; consumed by `decDPD.h`.
- Integration role: ensures large global lookup tables have toolchain-private symbol names when built as part of libgcc.
- Risks: only listed tables are renamed; if a new table is added to `decDPD.h` without updating this file, libgcc symbol policy becomes inconsistent.
- Study notes: unlike `decContextSymbols.h`, this file remaps data symbols, not functions.

## `sources/binutils-gdb/libdecnumber/decDouble.c`
- Purpose: instantiates the decimal64 (`decDouble`) implementation by binding generic shared source (`decCommon.c`, `decBasic.c`) through a dense macro layer.
- Important symbols/config: format constants `DECPMAX`, `DECEMIN`, `DECBYTES`, `DECLETS`, `DECQTINY`; wider-format bridge constants `DECWBYTES`, `DECWPMAX`, `DECWBIAS`; API remaps from generic `decFloat*` names to concrete `decDouble*`.
- Dependencies: public headers `decContext.h`, `decDouble.h`; local `decNumberLocal.h`; textually includes `decCommon.c` and `decBasic.c`, so those files provide the real implementations.
- Integration role: template-instantiation mechanism for decimal floating support. The same generic code can target multiple fixed-width decimal formats by changing macro bindings.
- Risks: heavy macro indirection makes debugging and static analysis harder; textual `.c` inclusion means compile environment and macro hygiene are critical; wrong constant mapping would corrupt encoding, range handling, or widening behavior.
- Study notes: this file contains no executable bodies itself; understanding behavior requires following the macro contract expected by `decCommon.c` and `decBasic.c`. The “next-wider format” mapping to `decQuad` shows cross-format conversions are built into the generic layer.

## `sources/binutils-gdb/libdecnumber/decDouble.h`
- Purpose: public API and type definition for IEEE 754 decimal64 values represented as `decDouble`.
- Important symbols/config: format constants `DECDOUBLE_Bytes=8`, `DECDOUBLE_Pmax=16`, exponent range `Emin=-383`/`Emax=384`, bias `398`, `DECDOUBLE_Declets=5`, derived `DECDOUBLE_Ehigh`; `union decDouble` exposes byte/short/word/optional 64-bit views.
- API surface: constructors/converters (`decDoubleFromString`, `decDoubleToString`, `decDoubleFromWider`, `decDoubleToWider`), arithmetic (`decDoubleAdd`, `decDoubleFMA`, `decDoubleQuantize`, etc.), predicates/classification (`decDoubleIsNaN`, `decDoubleClass`), and low-level coefficient/exponent accessors.
- Dependencies: `decContext.h`, `decQuad.h`, and `decDoubleSymbols.h`; macros at end assume `decimal64ToNumber`/`decimal64FromNumber` exist elsewhere.
- Integration role: canonical header clients include to manipulate decimal64 values without directly handling bit encoding; also acts as ABI contract for libdecnumber/libgcc consumers.
- Risks: union-based raw storage/viewing may be sensitive to endianness and aliasing assumptions handled elsewhere; the `decDoubleToNumber`/`FromNumber` macros hide a dependency on `decimal64` compatibility and can produce build surprises if those types/functions are not visible.
- Study notes: the API is split between value-level decimal64 operations and bridge functions to/from wider `decQuad`; the comment about macro-based decNumber conversions shows an intentional effort to avoid hard link-time dependency from this header alone.

## `sources/binutils-gdb/libdecnumber/decDoubleSymbols.h`
- Purpose: libgcc symbol-renaming header for the `decDouble` API.
- Important symbols/config: under `IN_LIBGCC2`, nearly every exported `decDouble*` function is macro-mapped to an internal `__decDouble*` name.
- Dependencies: preprocessor-only; included by `decDouble.h`.
- Integration role: keeps the public source-level API stable while allowing libgcc to export/internalize prefixed symbols.
- Risks: `decDoubleFromPackedChecked` is declared in `decDouble.h` but not remapped here, which stands out as a possible omission or intentional non-libgcc export difference.
- Study notes: compare this file against `decDouble.h` when auditing ABI completeness.

## `sources/binutils-gdb/libdecnumber/decExcept.c`
- Purpose: minimal test support for decimal floating-point exception handling.
- Important symbols/config: static global `__dfp_except_flags`; functions `__dfp_clear_except`, `__dfp_test_except`, `__dfp_raise_except`.
- Dependencies: `fenv.h`, `dconfig.h`, `decContext.h`, `decExcept.h`.
- Integration role: substitutes for real floating-point environment handling during libgcc/libdecnumber testing; `DFP_HANDLE_EXCEPTIONS` in the header routes exception signaling here.
- Risks: explicitly “not sufficient for real use”; global state is process-wide and not thread-safe; no interaction with host `fenv` beyond reusing flag constants; no masking/trapping semantics.
- Study notes: this is a shim, not a full IEEE exception implementation. Treat it as harness support, not production runtime behavior.

## `sources/binutils-gdb/libdecnumber/decExcept.h`
- Purpose: header for the temporary decimal exception shim.
- Important symbols/config: `DFP_EXCEPTIONS_ENABLED 1`; `DFP_HANDLE_EXCEPTIONS(A)` macro forwards directly to `__dfp_raise_except(A)`; declarations for clear/test/raise helpers.
- Dependencies: `fenv.h`, `dconfig.h`, `decContext.h`.
- Integration role: gives decimal code a compile-time hook for exception signaling without binding to a full runtime facility.
- Risks: the macro interface always enables exception handling and does not model host-specific trap control or environment save/restore.
- Study notes: this abstraction boundary is very thin; most behavior is in callers deciding which `fenv`-style flags to pass.

## `sources/binutils-gdb/libdecnumber/decLibrary.c`
- Purpose: provides temporary helper entry points around host `_Decimal32/_Decimal64/_Decimal128` values, specifically infinity detection.
- Important symbols/config: conversion hooks `__host_to_ieee_32/64/128`; exported predicates `isinfd32`, `isinfd64`, `isinfd128`; helper declaration `__dec_byte_swap` is present but unused in this file.
- Dependencies: `dconfig.h`, `decContext.h`, `decimal32.h`, `decimal64.h`, `decimal128.h`, plus `decNumber`/`decimal*ToNumber`/`decNumberIsInfinite` from those headers.
- Integration role: bridges compiler built-in decimal floating types to libdecnumber’s canonical IEEE encodings, then reuses generic `decNumber` classification logic.
- Risks: correctness depends on external `__host_to_ieee_*` conversions; unused `__dec_byte_swap` declaration suggests endian-related support lives elsewhere; file only covers infinity classification, so “library support” here is intentionally narrow.
- Study notes: each `isinfd*` follows the same pipeline: host decimal -> IEEE encoded struct -> `decNumber` -> predicate. That pattern likely generalizes to other host-decimal helper routines outside this subset.
