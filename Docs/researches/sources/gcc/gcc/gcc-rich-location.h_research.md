# Research: sources/gcc/gcc/gcc-rich-location.h

## Purpose
`gcc-rich-location.h` declares `gcc_rich_location`, GCC’s non-copyable extension of libcpp’s `rich_location`, adding convenience APIs for GCC tree nodes, nearby-location coalescing, and formatted fix-it insertion.

## Important APIs/data structures
- `class gcc_rich_location : public rich_location` is the central abstraction.
- Constructors allow initialization from a bare `location_t` or from a `location_t` plus optional `range_label` and highlight color.
- GCC-specific helpers are `add_expr`, `maybe_add_expr`, `add_fixit_misspelled_id`, and `add_fixit_insert_formatted`.
- Nearby-location helpers are the two overloads of `add_location_if_nearby`, one taking `diagnostics::source_print_policy` and one taking `diagnostics::context`.

## Control flow
- This header is declarative. The constructors immediately forward to the base `rich_location` constructor with the global `line_table`.
- The intended usage flow is documented in comments: callers create a rich location around a primary site, attempt to merge nearby secondary locations, and emit either a single diagnostic or a fallback note.

## Dependencies
- Includes `rich-location.h` and forward-declares `diagnostics::source_print_policy`.
- Relies on GCC types such as `location_t`, `tree`, `range_label`, and `diagnostics::context` from prior includes in users of the header.

## Integration points
- Serves as the public declaration side for the implementation in `gcc-rich-location.cc`.
- Bridges generic rich-location support from libcpp with GCC-specific entities such as `tree` expressions and diagnostic context types.
- The `add_location_if_nearby` comment explicitly ties the class to `diagnostics/source-printing.cc`.

## Risks
- As with many GCC headers, it assumes inclusion order provides underlying core types; misuse outside GCC’s normal include environment can fail.
- The class inherits the non-copyable behavior of `rich_location`, so callers must manage instances by reference/value carefully.
- The behavior of `add_location_if_nearby` is not local to this header, so users need to understand an implementation that lives in another subsystem.

## Test/build signals
- The strongest signal is successful compilation of diagnostic code that constructs `gcc_rich_location` and calls the helper APIs.
- Diagnostic rendering tests that exercise nearby secondary locations and fix-it formatting validate this interface transitively.
