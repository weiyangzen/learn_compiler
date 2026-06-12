# Research: sources/cargo/src/bin/cargo/commands/search.rs

## Purpose
This file implements `cargo search`, turning free-form query words into a registry search request with an optional result limit.

## Important APIs/data structures
The command centers on `cli()` and `exec`. The main local data manipulation is the limit clamp to 100 and the conversion of multiple query tokens into a `+`-joined search string.

## Control flow
`exec` resolves the registry/index target, parses the optional limit, clamps it to the backend maximum, joins positional query fragments, and calls `ops::search`.

## Dependencies
It depends on `cargo::ops` and shared registry/index parsing from the command prelude. It also uses `std::cmp::min` to enforce the documented maximum result count.

## Integration points
The command is a thin bridge to registry search infrastructure. The query-joining behavior is the only notable local transformation before the backend handles network interaction and result formatting.

## Risks
Query token joining and limit clamping are simple but user-visible behaviors. Registry selection and network availability are external risk factors beyond the small local wrapper.

## Test/build signals
There are no local tests. The main signals are typed limit parsing, deterministic clamping, and successful delegation to `ops::search`.
