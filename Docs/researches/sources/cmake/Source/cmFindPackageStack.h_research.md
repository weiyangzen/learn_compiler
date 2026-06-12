# Research: sources/cmake/Source/cmFindPackageStack.h

## Purpose
Defines immutable data structures used to represent nested `find_package()` calls and package metadata discovered from config/CPS files.

## Important APIs/Data Structures
- `cmPackageInformation` stores normalized package metadata: `Directory`, `Version`, `Description`, `License`, `Website`, `PackageUrl`, and declared `Components`.
- `cmFindPackageCall` represents one stack entry with `Name`, `PackageInfo`, and `Index`.
- `cmFindPackageStack` derives from `cmConstStack<cmFindPackageCall, cmFindPackageStack>` to provide persistent-stack semantics with cheap copies.

## Control Flow
- This header is data-model focused rather than algorithmic.
- A caller creates `cmFindPackageCall` instances and pushes them through `cmConstStack` operations inherited by `cmFindPackageStack`.
- Sharing `PackageInfo` via `std::shared_ptr<cmPackageInformation const>` lets multiple stack snapshots reference the same package metadata without copying.

## Dependencies
- Uses `cmConstStack`, `cm::optional`, STL strings/sets, and shared ownership.
- Designed to pair with `cmFindPackageCommand` and other package-resolution code that needs nested call provenance.

## Integration Points
- Carries the "actual package contents" view, not just raw user arguments, so it is suitable for diagnostics and recursive dependency handling.
- The `extern template` declaration coordinates with [cmFindPackageStack.cxx](/home/sansha-2/Github/learn_compiler/sources/cmake/Source/cmFindPackageStack.cxx:1).

## Risks
- The distinction between requested package arguments and discovered package metadata is important; callers that conflate them may report misleading information.
- Shared ownership of `PackageInfo` avoids copies but makes stale metadata propagation possible if callers expect mutable updates.

## Test/Build Signals
- Good tests would validate push/pop/value semantics of `cmFindPackageStack`, preservation of `Index` ordering, and metadata sharing across snapshots.
- Build sensitivity is low and mostly limited to template instantiation consistency.
