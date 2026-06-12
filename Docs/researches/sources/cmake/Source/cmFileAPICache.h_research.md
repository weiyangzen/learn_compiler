# Research: sources/cmake/Source/cmFileAPICache.h

## Purpose
`cmFileAPICache.h` declares the `cache` file-API dump entry point. It provides the narrow interface that lets `cmFileAPI` ask for a cache-object payload without exposing the internal serializer implementation.

## Important APIs/data structures
- `extern Json::Value cmFileAPICacheDump(cmFileAPI& fileAPI, unsigned int version);`
- Uses only a forward declaration of `cmFileAPI` and the JSON value type.

## Control flow
1. `cmFileAPI::BuildCache` invokes `cmFileAPICacheDump`.
2. The implementation serializes cache entries/properties into JSON and returns the object body.
3. `cmFileAPI` wraps that body with kind/version metadata and writes it to the reply directory.

## Dependencies
- `cmConfigure.h` for configuration compatibility.
- `Json::Value` from the vendored JSON library.
- Forward declaration of `cmFileAPI`.

## Integration points
- Separates protocol orchestration in `cmFileAPI` from cache serialization logic in `cmFileAPICache.cxx`.
- Keeps the serializer helper type private to the translation unit.

## Risks
- The interface carries only an integer `version`, so compatibility branching is implicit and easy to forget if new cache schema versions are added later.

## Test/build signals
- No local logic is present, but this function is part of the object-dumper set exercised through file-API tests for cache replies.
