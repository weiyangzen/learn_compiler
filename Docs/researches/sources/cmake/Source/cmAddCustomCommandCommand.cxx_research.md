# Research: sources/cmake/Source/cmAddCustomCommandCommand.cxx

## Purpose
Implements the large `add_custom_command()` parser and builder. It translates a keyword-rich command signature into `cmCustomCommand` objects attached either to outputs or targets.

## Important APIs/Data Structures
- Primary entry point is `cmAddCustomCommandCommand`.
- Exposes or references `cmSystemTools::FileIsFullPath`.
- Exposes or references `cmGeneratorExpression::Find`.
- Exposes or references `cmSystemTools::ConvertToUnixSlashes`.
- Exposes or references `cmSystemTools::CollapseFullPath`.
- Depends on `cmCustomCommand.h` for core behavior.

## Control Flow
The function starts with required-argument checks, initializes accumulators for outputs, byproducts, dependencies, depfiles, job-control flags, comments, and command lines, then walks `args` with an explicit state machine. Keyword recognition is split across supported-keyword sets, policy `CMP0175` influences missing-value handling, and the parser differentiates TARGET and OUTPUT forms before constructing or appending to a `cmCustomCommand`. The final stage validates illegal combinations such as APPEND-specific restrictions, normalizes paths, and hands the completed command back to `cmMakefile` or `cmTarget`.

## Dependencies
- Includes `cmAddCustomCommandCommand.h`.
- Includes `algorithm`.
- Includes `iterator`.
- Includes `set`.
- Includes `unordered_set`.
- Includes `utility`.
- Includes `cm/memory`.
- Includes `cmext/string_view`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmAddCustomCommandCommand.h` is the closest local implementation/declaration partner.

## Risks
This file is policy-sensitive, signature-sensitive, and stateful, so it is a high regression surface. Small changes to keyword ordering, append semantics, path normalization, or generator-expression handling can alter dependency graphs, rebuild behavior, or backend-specific command emission.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmAddCustomCommandCommand.cxx` with about 581 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
