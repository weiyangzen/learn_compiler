# Research: sources/gcc/gcc/rust/resolve/rust-name-resolution.h

## Purpose
This header defines the tiny wrapper types used by the new resolver to represent a use site (`Usage`) and a resolved declaration (`Definition`).

## Important APIs/Data Structures
- `class Usage` with `NodeId id` and an `operator<` used for ordered-map keys.
- `class Definition` with `NodeId id`.

## Control Flow
These types are value wrappers only. They are created by resolution passes and stored in `NameResolutionContext::resolved_nodes`, then later consumed by canonical-path lookup and downstream passes.

## Dependencies
The file assumes `NodeId` is already available from surrounding includes and lives in `Rust::Resolver2_0` without additional dependencies.

## Integration Points
`NameResolutionContext`, `ForeverStack`, and the late resolver all use these wrappers when recording and replaying resolution results. They make the intent of a `NodeId` slightly more explicit than using raw integers everywhere.

## Risks
`Usage::operator<` is intentionally non-obvious (`return other.id < id`), which still produces an ordering but can surprise maintainers reading map behavior. The types are also thin wrappers with no validation or namespace information.

## Test/Build Signals
This is a minimal declaration file with no runtime checks. Its only build signal is that ordered maps and wrapper construction compile cleanly.
