# Research: sources/gcc/gcc/value-range-pretty-print.h

## Purpose
`value-range-pretty-print.h` declares the visitor object used to pretty-print GCC value ranges. It is the narrow interface between the polymorphic `vrange` hierarchy and GCC's `pretty_printer`.

## Important APIs/Data Structures
- `class vrange_printer : public vrange_visitor`
- Constructor `vrange_printer(pretty_printer *)`
- Visitor overrides:
  - `visit(const unsupported_range &)`
  - `visit(const irange &)`
  - `visit(const prange &)`
  - `visit(const frange &)`
- Private helpers:
  - `print_frange_nan`
  - `print_real_value`
- Member `pretty_printer *pp`: shared sink for all rendering.

## Control Flow
- The header sets up classic visitor dispatch: a `vrange` instance calls the matching `visit` method through `accept`.
- All formatting state is externalized through the supplied `pretty_printer`, so the printer is stateless except for the output sink.
- Floating-point formatting is intentionally split into helper methods because NaN and endpoint formatting are separate concerns in `frange`.

## Dependencies
- Depends on `vrange_visitor`, `unsupported_range`, `irange`, `prange`, and `frange` from the value-range subsystem.
- Depends on GCC's `pretty_printer` type and floating-point support types such as `REAL_VALUE_TYPE`.

## Integration Points
- Used by `value_range::print` in [`value-range.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.cc).
- Exposes a single reusable printer class for dump infrastructure anywhere a `vrange` can be visited.
- The visitor shape means new range subclasses would require both `vrange_visitor` and this printer to be extended together.

## Risks
- The header is small, but it codifies a closed set of printable range variants; representation growth elsewhere can silently leave printing incomplete if this visitor is not updated.
- Because output is driven by subtype-specific visitors, any mismatch between subtype invariants and printer expectations can produce misleading debug output rather than compile failures.

## Test/Build Signals
- No direct tests live in the header.
- Build correctness is mostly type-driven: the visitor overrides must match the virtual interface from `vrange_visitor`.
- Runtime confidence comes from the implementation in [`value-range-pretty-print.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range-pretty-print.cc) and the broader range subsystem's dump/debug usage.
