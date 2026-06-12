# Research: sources/gcc/gcc/obstack-utils.h

## Purpose
This header provides a small RAII wrapper, `obstack_watermark`, for memory allocated from a GCC obstack. It lets code scope temporary obstack allocations and automatically free them unless ownership is explicitly retained.

## Important APIs/Data Structures
- `class obstack_watermark`
- Constructor: `obstack_watermark (obstack *ob)` stores the obstack and immediately records a keep point.
- Move constructor: defaulted, allowing ownership transfer across scopes/returns.
- Destructor: `obstack_free (m_obstack, m_start)` rewinds the obstack to the saved watermark.
- Conversion operator: `operator obstack *() const` allows direct use in APIs/macros expecting `obstack *`.
- `keep()`: updates `m_start` to the current end of the obstack via `XOBNEWVAR (..., char, 0)`.
- Copy is disabled via `DISABLE_COPY_AND_ASSIGN`.

## Control Flow
Typical usage constructs a watermark before temporary allocations. If the scope exits without calling `keep()`, all allocations made since the last watermark are released in the destructor. Calling `keep()` advances the baseline so earlier allocations survive while later ones remain scoped. Move construction transfers responsibility to the new owner, preserving the cleanup boundary.

## Dependencies
- Requires GCC obstack support and macros such as `XOBNEWVAR`.
- Uses `obstack_free`, `obstack`, and `DISABLE_COPY_AND_ASSIGN`, so it depends on surrounding GCC utility headers/types.

## Integration Points
- Intended for parser, analysis, or temporary-construction code that already allocates on obstacks.
- The implicit `obstack *` conversion makes it easy to adopt incrementally without rewriting existing allocation call sites.

## Risks
- Destructor assumes `m_obstack` and `m_start` remain valid; misuse across obstack lifetime boundaries would be unsafe.
- Implicit pointer conversion improves ergonomics but can hide ownership semantics from readers.
- The class is only safe for stack-like obstack allocation patterns; it does not provide general memory ownership.

## Test/Build Signals
- Header-only utility with no direct tests here.
- Compile-time signal is straightforward: it should be includable anywhere obstack APIs are available.
- Runtime confidence comes from code paths that early-return or move-transfer temporary obstack allocations without leaks or over-retention.
