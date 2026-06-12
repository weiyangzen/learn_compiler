# Research: sources/ccache/src/ccache/util/tokenizer.cpp
## Purpose
`tokenizer.cpp` implements the iterator advancement logic for the lightweight tokenizer abstraction.

## Important APIs/Data Structures
The core methods are `Tokenizer::Iterator::advance` and `operator*`. They operate on the original `Tokenizer`’s string view, delimiter set, mode, and delimiter-inclusion policy.

## Control Flow
`advance` updates `m_left` and `m_right` by scanning for the next delimiter with `find_first_of`, looping when empty tokens should be skipped. `operator*` returns the current substring and optionally extends it by one byte to include the delimiter when requested.

## Dependencies
It depends only on `tokenizer.hpp`.

## Integration Points
This file is indirectly consumed by all `string.cpp` split helpers and any other code iterating `Tokenizer` directly.

## Risks
The implementation is byte-oriented and does not understand multibyte delimiters or grapheme boundaries. Including delimiters is also only meaningful when the delimiter is a single byte in the underlying string.

## Test/Build Signals
Edge cases include trailing delimiters, repeated delimiters with `skip_empty`, and ensuring that `operator*` does not overrun at end-of-string.
