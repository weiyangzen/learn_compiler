# Research: sources/ccache/unittest/test_util_tokenizer.cpp

## Purpose
This file validates generalized token splitting helpers exposed through `util::split_into_views` and wrapped as tokenizer behavior.

## Important APIs/data structures
- `util::Tokenizer::Mode::{include_empty, skip_empty}`.
- `util::Tokenizer::IncludeDelimiter::{no, yes}`.
- `util::split_into_views(input, separators, mode, include_delimiter)`.
- Local `SplitTest` helper that checks vectorized token results.

## Control flow
The suite enumerates four behavioral modes: include-empty, skip-empty, include-delimiter while keeping empty tokens, and include-delimiter while skipping empties. Each subcase runs multiple string/separator combinations to verify how leading, trailing, repeated, and mixed delimiters are represented in the token stream.

## Dependencies
It depends on `ccache/util/string.hpp`, doctest, and standard string/vector support.

## Integration points
These helpers support higher-level string parsing across config, path, and command-line utilities. Because the suite works on views rather than copies, it also protects lightweight parsing behavior.

## Risks
Tokenizer behavior is deceptively subtle; delimiter-inclusion policy changes can break many callers. The suite is exact about corner cases like repeated separators and trailing delimiters.

## Test/build signals
The tokenizer suite is a compact but useful regression signal for string-splitting semantics shared across utility code.
