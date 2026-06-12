# Research: sources/ccache/src/ccache/storage/remote/remotestorage.cpp

## Purpose
Provides the shared timeout-attribute parsing helper for remote storage backends.

## Important APIs/data structures
Implements `RemoteStorage::Backend::parse_timeout_attribute(const std::string&)`.

## Control flow
The function parses an unsigned integer in the range `1..60000` and returns it as milliseconds. Invalid values are converted into `RemoteStorage::Backend::Failed` by way of `util::value_or_throw`.

## Dependencies
Depends on `util::parse_unsigned`, `util::value_or_throw`, and the `Failed` exception type declared in `remotestorage.hpp`.

## Integration points
HTTP and Redis backends both use this helper for `connect-timeout` and `operation-timeout` attribute parsing, which keeps their configuration grammar aligned.

## Risks
The helper assumes timeout attributes are integer milliseconds only. Changing units or accepted ranges would affect all remote backends simultaneously.

## Test/build signals
This is common parsing infrastructure, so backend config tests indirectly validate it. The low complexity makes regression risk mostly about agreed configuration semantics.
