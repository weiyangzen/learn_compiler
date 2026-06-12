# Research: sources/gcc/gcc/wide-int-print.cc

## Purpose
`wide-int-print.cc` implements string and stream formatting for GCC `wide_int` values in decimal and hexadecimal form, including pretty-printer support for large precisions.

## Important APIs/data structures
- Public printing entry points:
  - `print_dec(const wide_int_ref &, char *, signop)`
  - `print_dec(const wide_int_ref &, FILE *, signop)`
  - `print_decs(...)`
  - `print_decu(...)`
  - `print_hex(...)`
  - `pp_wide_int_large(pretty_printer *, const wide_int_ref &, signop)`
- Local macro:
  - `BLOCKS_NEEDED(PREC)` for HWI-block sizing.
- Uses `wide_int_ref`, `widest2_int`, and `pretty_printer`.

## Control flow
- `print_dec` is a small signedness dispatcher.
- `print_decs` chooses among three cases:
  - small values or single-block values use direct `sprintf`;
  - negative multi-block values widen to `widest2_int`, print `-`, then reuse unsigned printing on the negated magnitude;
  - positive multi-block values reuse `print_decu`.
- `print_decu` has two paths:
  - small values print directly as one host integer;
  - large values repeatedly divide by `10^19`, emit zero-padded 19-digit chunks in reverse, then reorder them in place for the final decimal string.
- `print_hex` prints `0x0` for zero or otherwise scans blocks from most significant to least significant, printing the first nonzero chunk without padding and later chunks padded to full HWI width.
- `FILE *` overloads size a stack buffer first, then fall back to `XALLOCAVEC` when the helper in the header says the value is too large.
- `pp_wide_int_large` always heap/alloca-allocates a suitably large decimal buffer before passing it to the GCC pretty-printer.

## Dependencies
- Includes `pretty-print.h` and depends on the `wide_int` interfaces declared elsewhere.
- Uses formatting macros like `HOST_WIDE_INT_PRINT_UNSIGNED`, `HOST_WIDE_INT_PRINT_PADDED_HEX`, and `PRIu64`.

## Integration points
- This file is the implementation behind [sources/gcc/gcc/wide-int-print.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/wide-int-print.h).
- Used by dump/debug code and selftests in the wide-int subsystem.
- `pp_wide_int_large` integrates with GCC’s generic pretty-printer rather than raw `FILE *` output.

## Risks
- Decimal formatting for large values depends on repeated division and manual chunk reversal; off-by-one or chunk-order bugs would surface as wrong textual output, not type failures.
- The code assumes buffer-sizing helpers are accurate; underestimation would be dangerous.
- Hex printing uses precision-driven block iteration, so unusual precisions must remain consistent with `wi::extract_uhwi`.

## Test/build signals
- No local selftests here, but [sources/gcc/gcc/wide-int.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/wide-int.cc) contains selftests that explicitly validate decimal and hex output.
- Build coupling is modest: failures usually come from changes in `wide_int` APIs or formatting macro definitions.
