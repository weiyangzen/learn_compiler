# Research: sources/ccache/src/ccache/util/args.hpp

## Purpose
Declares the `util::Args` container abstraction used to store and manipulate command arguments.

## Important APIs/data structures
Key items are `Args::ResponseFileFormat`, the iterator typedefs over the internal `std::deque<std::string>`, factory methods `from_argv`, `from_string`, `from_response_file`, `parse_response_file_content`, and a broad set of mutators and conversions such as `to_argv`, `push_back`, `push_front`, `replace`, and equality operators.

## Control flow
The header exposes `Args` as both a sequence container and a higher-level CLI helper. Inline methods cover common trivial operations, while heavier parsing and mutation logic lives in the implementation file.

## Dependencies
Depends on deque, filesystem paths, strings, vectors, and optional values.

## Integration points
Used anywhere ccache builds subprocess invocations or parses argument-like content. The raw `const char*` vector returned by `to_argv()` is specifically meant to bridge to `execv`-style C APIs.

## Risks
The container owns strings, so any raw pointers from `to_argv()` are only valid as long as the `Args` object remains unchanged. The combination of container and parsing responsibilities makes this a central point for command-line semantic bugs.

## Test/build signals
Rich iterator and modifier support indicates the type is used pervasively, not just as a thin wrapper. Comments around `to_argv()` and response-file formats document intended interop constraints clearly.
