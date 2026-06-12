# Research: sources/gcc/gcc/m2/pge-boot/GFpuIO.h

## Purpose
`GFpuIO.h` declares fixed-format numeric I/O routines for `REAL`, `LONGREAL`, and `LONGINT` values in the generated GNU Modula-2 runtime. In the provided subset it is an interface-only file; no implementation source is listed alongside it.

## Important APIs/Data Structures
- There are no public structs or opaque handles.
- Real-number APIs:
  - `FpuIO_ReadReal`, `FpuIO_WriteReal`, `FpuIO_StrToReal`, `FpuIO_RealToStr`
  - `FpuIO_ReadLongReal`, `FpuIO_WriteLongReal`, `FpuIO_StrToLongReal`, `FpuIO_LongRealToStr`
- Integer APIs:
  - `FpuIO_ReadLongInt`, `FpuIO_WriteLongInt`, `FpuIO_StrToLongInt`, `FpuIO_LongIntToStr`
- Width/precision control is explicit in the write and conversion functions through `TotalWidth`, `FractionWidth`, or `n`.

## Control Flow
- Interface-level control flow has three patterns:
  - stream input into caller-provided numeric storage (`Read*`),
  - stream output from a numeric value with width controls (`Write*`),
  - in-memory string conversion to and from caller-provided buffers (`StrTo*`, `*ToStr`).
- Because the implementation is not part of the listed subset, parsing rules, rounding behavior, overflow handling, and the exact stream backend are not visible here.

## Dependencies
- The header depends only on `<stdbool.h>` and generated linkage macros; unlike many siblings it does not include `GSYSTEM.h`.
- The ABI is controlled through `_FpuIO_C` / `EXTERN` and wrapped in `extern "C"` for C++ consumers.

## Integration Points
- The naming and function set imply integration with the broader GNU Modula-2 I/O stack, likely alongside `GFIO`/`GIO`, but no direct includes tie it to those modules in this header.
- The string-conversion functions use the same array-plus-high-bound convention as the rest of the generated interfaces, so they are ABI-compatible with other generated runtime code.

## Risks
- The API exposes no explicit error channel; all parse and formatting failures must be inferred from output values or hidden runtime mechanisms outside this header.
- Width and fraction parameters are caller-controlled, so invalid combinations or undersized buffers are likely edge cases that must be handled by the unseen implementation.
- Because stream and string conversions share similar names, callers can easily choose the wrong path if they are not careful about buffer ownership versus I/O side effects.

## Test/Build Signals
- The banner identifies this file as generated from `FpuIO.def`, so it is part of a generated ABI.
- Since there is no implementation source in the listed subset, successful build verification requires linking against runtime objects outside this work item.
- The explicit numeric conversion surface suggests this header is used to avoid depending on host `printf`/`scanf` semantics directly, which is an architectural signal for deterministic runtime formatting.
