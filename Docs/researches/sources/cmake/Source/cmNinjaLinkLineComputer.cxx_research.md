# Research: sources/cmake/Source/cmNinjaLinkLineComputer.cxx

## Purpose
Implements the Ninja-specific override for converting library references during link-line generation.

## Important APIs/data structures
- Class: `cmNinjaLinkLineComputer`, derived from `cmLinkLineComputer`.
- Methods implemented: constructor and `ConvertToLinkReference`.
- Stores a `cmGlobalNinjaGenerator const* GG`.

## Control flow
- The constructor forwards output conversion and state-directory context to the base `cmLinkLineComputer` and stores the Ninja global generator.
- `ConvertToLinkReference` delegates every input path/reference through `GG->ConvertToNinjaPath`.

## Dependencies
- Depends on `cmGlobalNinjaGenerator` and the base `cmLinkLineComputer`.

## Integration points
- Used wherever Ninja generators need link-line computation that preserves Ninja’s path conventions rather than generic makefile or shell conventions.

## Risks
- The implementation is intentionally thin, so correctness hinges almost entirely on `ConvertToNinjaPath`.
- A null or mismatched global generator would be catastrophic, though construction suggests that should not happen in normal use.

## Test/build signals
- Coverage should verify that paths with spaces or generator-specific normalization are converted as Ninja expects.
- Build signals are simple virtual-override correctness and linkage against the Ninja generator layer.
