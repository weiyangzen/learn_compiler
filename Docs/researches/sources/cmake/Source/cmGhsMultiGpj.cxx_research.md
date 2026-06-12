# Research: sources/cmake/Source/cmGhsMultiGpj.cxx

## Purpose
Provides the string mapping between internal Green Hills MULTI project type enums and the textual GPJ section tags written into generated project files.

## Important APIs/data structures
- Static `GHS_TAG[]` table: stores the canonical emitted GPJ tags.
- `GhsMultiGpj::GetGpjTag(Types)`: converts an enum value to the matching tag string.
- `GhsMultiGpj::WriteGpjTag(Types, std::ostream&)`: emits the tag followed by a newline.

## Control flow
`GetGpjTag` switches over the `Types` enum and indexes the static tag array for supported values. Unknown enum values fall back to an empty string. `WriteGpjTag` is a thin wrapper that delegates the lookup and writes the result to the output stream.

## Dependencies
- `<ostream>` only.
- The enum contract defined in `cmGhsMultiGpj.h`.

## Integration points
This mapping is consumed by `cmGhsMultiTargetGenerator` and likely other GHS MULTI generator components whenever they open a `.gpj` file or source-group subproject file and need the correct leading tag.

## Risks
- The array order must remain perfectly aligned with the `Types` enum values in the header; reordering either side would silently emit wrong GPJ tags.
- The default empty-string fallback suppresses hard failures for unknown values, which can hide enum mismatches until downstream tool behavior fails.

## Test/build signals
Compilation is trivial. Runtime signals come from generated GPJ file headers: each target kind should begin with the expected Green Hills tag such as `[Program]`, `[Library]`, or `[Subproject]`.
