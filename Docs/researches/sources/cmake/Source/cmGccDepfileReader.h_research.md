# Research: sources/cmake/Source/cmGccDepfileReader.h

## Purpose
Declares the public API for reading GCC-style depfiles into a structured dependency representation.

## Important APIs/Data Structures
- `enum class GccDepfilePrependPaths { All, Deps }` controls whether the optional prefix is applied to rule outputs as well as dependency paths.
- `cmReadGccDepfile` returns `cm::optional<cmGccDepfileContent>` and accepts a depfile path, optional prefix, and prepend policy.

## Control Flow
- The declaration advertises a two-stage operation: parse the depfile and optionally rewrite relative paths under a prefix before returning structured output.

## Dependencies
- Depends on `cmGccDepfileReaderTypes.h` for the content model and `cm::optional` for failure signaling.

## Integration Points
- Serves as the entry point for any code that wants structured depfile parsing without depending on lexer internals.

## Risks
- The prefix policy is compact but non-obvious; callers must understand whether output rules should be rebased or left untouched.
- `nullopt` is intentionally lightweight, so consumers needing diagnostics must add their own context.

## Test/Build Signals
- Declaration-level tests are minimal; most value comes from implementation tests covering both prepend modes and parse failure.
