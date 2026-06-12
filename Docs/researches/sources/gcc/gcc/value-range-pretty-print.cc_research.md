# Research: sources/gcc/gcc/value-range-pretty-print.cc

## Purpose
`value-range-pretty-print.cc` is the human-readable formatting layer for GCC value ranges. It implements visitor-based rendering for integer, pointer, floating, and unsupported ranges so dumps and diagnostics can show canonical range state.

## Important APIs/Data Structures
- `vrange_printer::visit(const unsupported_range &)`: prints unsupported ranges as `UNDEFINED` or `VARYING`.
- `vrange_printer::visit(const irange &)`: prints integer multiranges and optional bitmask information.
- `vrange_printer::visit(const prange &)`: prints pointer ranges and their bitmasks.
- `vrange_printer::visit(const frange &)`: prints floating ranges, endpoints, and NaN state.
- Helper functions:
  - `print_int_bound`: renders integer/pointer endpoints, mapping type extrema to `-INF` or `+INF`.
  - `print_irange_bitmasks`: dumps `MASK`/`VALUE` fields when known-bit information exists.
  - `vrange_printer::print_real_value`: prints decimal and hexadecimal floating values.
  - `vrange_printer::print_frange_nan`: prints `+-NAN`, `+NAN`, or `-NAN`.

## Control Flow
- Printing is entirely visitor-driven: callers create a `vrange_printer`, then call `vrange::accept`.
- Each `visit` implementation first handles special states:
  - `UNDEFINED` prints and returns immediately.
  - `VARYING` prints and returns immediately.
- Normal integer and pointer ranges print the type, one or more `[lb, ub]` pairs, and known-bit metadata when available.
- Floating ranges print endpoints only when the range is not a pure-NaN range; NaN state is always appended separately when relevant.
- Integer extrema are normalized to symbolic infinities to match the range subsystem's semantic interpretation of type-domain bounds.

## Dependencies
- Depends on GCC pretty-printing infrastructure from `tree-pretty-print.h`.
- Uses `gimple-range.h` and the range classes defined by [`value-range.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.h).
- Floating formatting relies on `real_to_decimal_for_mode`, `real_to_hexadecimal`, `real_isinf`, and `real_isnan`.

## Integration Points
- `value_range::print` in [`value-range.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.cc) is the main caller; this file is the presentation backend for generic range dumps.
- Dump files and debug helpers throughout ranger and related passes depend on these renderings for readable diagnostics.
- Because the printer accesses friend-visible internals such as `irange::m_bitmask` and `frange` NaN flags, it mirrors the true internal representation rather than a lossy public summary.

## Risks
- Formatting is diagnostic-facing, but misleading output would directly confuse debugging of subtle range bugs.
- `-INF`/`+INF` printing is symbolic rather than literal infinity for integer/pointer domains, so readers must interpret it as type extrema, not IEEE infinities.
- Floating rendering can expose canonicalization surprises, especially around NaN state and signed zero.
- The printer depends on friend access to private members, so representation changes in `vrange` subclasses require synchronized updates here.

## Test/Build Signals
- No local selftests appear in this file.
- Compilation validates visitor overrides against [`value-range-pretty-print.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range-pretty-print.h).
- Practical verification is indirect: dump/debug paths in the range subsystem use this code, and selftests in [`value-range.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.cc) exercise many printed states even if they do not assert on exact formatting.
