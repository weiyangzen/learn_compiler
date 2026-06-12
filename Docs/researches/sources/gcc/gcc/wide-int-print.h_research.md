# Research: sources/gcc/gcc/wide-int-print.h

## Purpose
`wide-int-print.h` declares wide-int printing APIs and provides inline buffer-sizing helpers so callers can decide whether a fixed stack buffer is sufficient.

## Important APIs/data structures
- Constant:
  - `WIDE_INT_PRINT_BUFFER_SIZE`
- Declarations:
  - `print_dec`, `print_decs`, `print_decu`, `print_hex`
  - `pp_wide_int_large`
- Inline sizing helpers:
  - `print_dec_buf_size`
  - `print_decs_buf_size`
  - `print_decu_buf_size`
  - `print_hex_buf_size`

## Control flow
- The sizing helpers compute a conservative required length from:
  - `wi.get_len()`
  - `wi.get_precision()`
  - whether the value is negative
  - whether signed or unsigned formatting is requested.
- `print_dec_buf_size` accounts for worst-case decimal digit count and uses full precision width for some negative multi-block cases.
- `print_hex_buf_size` computes required hex digits from represented HWI blocks, again widening for negative values.
- Each helper stores the required length via `unsigned int *len` and returns whether the request exceeds the fixed buffer macro.

## Dependencies
- Includes `<stdio.h>`.
- Depends on `wide_int_ref`, `signop`, `pretty_printer`, `HOST_BITS_PER_WIDE_INT`, `WIDE_INT_MAX_INL_PRECISION`, and `wi::neg_p`.

## Integration points
- Implemented by [sources/gcc/gcc/wide-int-print.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/wide-int-print.cc).
- Used by selftests and debug/dump paths to avoid unsafe fixed-buffer assumptions.
- `pp_wide_int_large` exists as the pretty-printer escape hatch when inline header-only helpers are insufficient.

## Risks
- The sizing formulas are intentionally approximate upper bounds; if they are tightened incorrectly, callers could allocate too little.
- The helpers assume wide-int canonicalization semantics that determine `get_len()` and sign extension behavior.

## Test/build signals
- No tests are present in the header.
- The main signal is API coupling: any change to wide-int precision/length semantics must be reflected here or printing code will mis-size buffers.
