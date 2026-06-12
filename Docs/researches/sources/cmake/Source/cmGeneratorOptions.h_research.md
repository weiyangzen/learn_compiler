# Research: sources/cmake/Source/cmGeneratorOptions.h

## Purpose
`cmGeneratorOptions.h` is a small shared-definition header that centralizes enum types describing generator-time option-selection modes. It provides strongly typed switches for output classification, dependency scanning strategy, build-step context, and Swift compilation mode.

## Important APIs/Data Structures
- `enum class cmSourceOutputKind`
  - `OutputOnly`
  - `OutputOrByproduct`
  This distinguishes whether callers should consider only declared outputs or also byproducts.
- `enum class cmDependencyScannerKind`
  - `CMake`
  - `Compiler`
  This selects the mechanism used to discover dependencies.
- `enum class cmBuildStep`
  - `Compile`
  - `Link`
  This identifies the build phase for which language flags or related options are being computed.
- `enum class cmSwiftCompileMode`
  - `Wholemodule`
  - `Incremental`
  - `Singlefile`
  - `Unknown`
  This records the strategy used for compiling Swift sources.

## Control Flow
- There is no executable control flow in this header. Its role is to constrain control flow in consumers by forcing explicit enum-based branching instead of loose integer or string flags.
- Because each enum is scoped (`enum class`), downstream code must qualify values explicitly, which reduces accidental cross-enum misuse.

## Dependencies
- The only project include is `cmConfigure.h`.
- No additional types are required beyond the language’s enum support, making this header intentionally lightweight and broadly reusable.

## Integration Points
- Any generator or build-rule code that needs to choose between output modes, dependency scanners, compile-vs-link flag generation, or Swift compile strategies can share these exact enums rather than duplicating ad hoc constants.
- In the context of this work item, the header is conceptually adjacent to file-set and generator-expression code because they all live in CMake’s generator layer, but this file itself is a generic option-definition utility rather than a file-set-specific implementation.

## Risks
- The enums have no helper functions or string conversions here, so downstream switches must be kept synchronized manually when new enum values are introduced.
- `cmSwiftCompileMode::Unknown` implies consumers may receive an unresolved mode and must handle it deliberately; silent fallthrough could mask unsupported Swift compilation paths.
- Because the header is shared and minimal, adding values can have wide compile and behavior impact across unrelated generator components.

## Test/Build Signals
- The main build signal is compile-time exhaustiveness pressure in downstream `switch` statements when warnings are enabled for unhandled enum values.
- Useful regression checks in consuming code would confirm:
  - byproduct-sensitive paths honor `cmSourceOutputKind`,
  - dependency lookup selects the intended scanner,
  - compile/link flag generation respects `cmBuildStep`,
  - Swift-specific generators handle all `cmSwiftCompileMode` cases, including `Unknown`.
