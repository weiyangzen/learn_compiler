# Research: sources/ccache/src/ccache/util/tokenizer.hpp
## Purpose
The header declares a range-for-friendly tokenizer that splits a string view on any of a set of delimiter characters.

## Important APIs/Data Structures
Important types are `Tokenizer`, `Tokenizer::Iterator`, `Mode` (`include_empty` vs `skip_empty`), and `IncludeDelimiter` (`no` vs `yes`).

## Control Flow
The iterator stores left/right bounds into the original string view. `begin()` starts at offset 0 and `end()` uses `npos`. Actual token advancement logic is delegated to `tokenizer.cpp`, while the header supplies range-compatible iterator operations.

## Dependencies
It depends on `assertions.hpp`, `<cstddef>`, and `<string_view>`.

## Integration Points
`string.cpp` builds `split_into_strings` and `split_into_views` on top of this tokenizer, so it is the shared tokenization primitive for many parsing helpers.

## Risks
The iterator is intentionally lightweight and not STL-complete; it is tuned for range-for use. The delimiter-inclusion option also changes token shapes subtly, so callers must choose modes carefully.

## Test/Build Signals
Runtime validation should cover empty-token skipping, delimiter inclusion, and end-iterator behavior.
