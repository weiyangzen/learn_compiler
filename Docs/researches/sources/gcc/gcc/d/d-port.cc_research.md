# Research: sources/gcc/gcc/d/d-port.cc

## Purpose
This file implements the DMD `Port` interface for compiler/system-specific utility functions. It provides case-insensitive memory comparison, uppercase conversion, floating literal overflow probes, endian-aware word/long reads, and fixed-width value stores.

## Important APIs/data structures
- String helpers: `Port::memicmp`, `Port::strupr`.
- Floating literal range checks: `Port::isFloat32LiteralOutOfRange`, `Port::isFloat64LiteralOutOfRange`.
- Endian readers: `Port::readwordLE`, `Port::readwordBE`, `Port::readlongLE`, `Port::readlongBE`.
- Raw store helper: `Port::valcpy`.
- Uses DMD `d_size_t`, `target.RealProperties`, and GCC floating parsing helpers.

## Control flow
The implementations are straightforward adapters. Case-insensitive compare walks byte-by-byte and falls back to uppercase comparison when raw bytes differ. Literal range checks parse strings directly into `float`/`double` mode `real_t` values and compare against target infinity. Endian readers manually assemble integers from byte buffers. `valcpy()` asserts alignment and writes based on the requested size, rejecting unsupported widths with `gcc_unreachable()`.

## Dependencies
- DMD root port interface from `dmd/root/port.h`.
- Target properties via `dmd/target.h`.
- GCC helpers from `tree.h` for floating parsing and macros like `TOUPPER`.

## Integration points
- Used by frontend parsing/runtime-neutral utility code through the `Port` abstraction.
- Shares floating overflow logic with other frontend numeric adapters.

## Risks
- `valcpy()` assumes alignment and only supports sizes 1, 2, 4, or 8.
- Range checks only test overflow-to-infinity and do not capture all malformed literal cases.
- Endian helpers are low-level and easy to misuse if callers pass undersized buffers.

## Test/build signals
- Literal parsing overflow tests and frontend utility tests around endian decoding or raw constant assembly exercise this file.
- Alignment/assert failures in `valcpy()` would surface quickly in debug builds.
