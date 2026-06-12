# Research: sources/cmake/Source/cmList.h

## Purpose

This header defines `cmList`, CMake's core in-memory representation of semicolon-delimited list values. It provides a value-type wrapper over `std::vector<std::string>` plus policy-aware list parsing, element expansion control, index translation, list mutation helpers, filtering/sorting/transform hooks, and legacy utility adapters used by command implementations such as `list()`.

## Important APIs and Data Structures

- `class cmList` is the main type. It aliases container-facing types from `std::vector<std::string>` and exposes STL-like iteration plus CMake-specific indexed access.
- Expansion control is modeled by `enum class EmptyElements` and `enum class ExpandElements`, which decide whether empty items are preserved and whether semicolon-delimited input strings are split into multiple elements.
- Constructors and `assign`/`append`/`insert` overloads accept `cm::string_view`, `std::string`, `cmValue`, iterators, `container_type`, and `cmList` itself. The overload set explicitly distinguishes string expansion from copying existing `cmList` elements without re-expansion.
- Indexed element APIs include `get_item`, `get_items`, `sublist`, `insert_items`, and `remove_items`. They rely on private helpers `ComputeIndex`, `ComputeInsertIndex`, `GetItems`, and `RemoveItems` to map CMake list semantics, including negative indexes and bounds checking, onto vector offsets.
- Bulk list operations include `remove_duplicates`, `filter`, `reverse`, `sort`, and `transform`. `SortConfiguration` captures sort order, comparison mode, case-sensitivity, and optional comparator-function name.
- Transform support is formalized by `TransformAction` and abstract `TransformSelector`, with selector variants `AT`, `FOR`, `REGEX`, and `PREDICATE`. Allocation is funneled through `TransformSelector::New...` factories.
- Static helper APIs mirror the instance APIs for direct use with `std::vector<std::string>` and `std::string`, including special string-concatenation `append`/`prepend` that avoid intermediate element expansion.
- Legacy compatibility helpers at the bottom of the file (`cmExpandList`, `cm::append(cmList&, ...)`, `operator+=`, `swap`) preserve older call patterns while steering code toward `cmList`.

## Control Flow

1. Most string-taking constructors and assignment methods clear current state and then call `append`/`insert`, which route through the private `Insert` helpers.
2. `Insert` is the central template path for population. When `ExpandElements::Yes` is active, each incoming value is recursively split/inserted according to CMake list rules; when disabled, raw elements are copied directly unless empty-element suppression drops them.
3. Indexed operations normalize CMake-style positions through `ComputeIndex` or `ComputeInsertIndex`, then delegate to vector operations. Public APIs document that invalid indices raise `std::out_of_range`.
4. High-level algorithms such as `filter`, `sort`, and `transform` expose declarative configuration in the header, while their concrete behavior is implemented out-of-line. The header still shows the command-shape contract and error types (`transform_error`, `std::invalid_argument`, `std::out_of_range`).
5. Conversion back to CMake representation runs through `to_string()` and `join()`, both ultimately joining stored values with `cmList::element_separator`.

## Dependencies

- Uses `cmValue` for optional string-valued inputs taken from CMake variable lookups.
- Uses `cm::string_view`, `cm/type_traits`, and `cmext/iterator` for efficient string handling and template constraints.
- References `cmMakefile` in `filter`, `sort`, and `transform` overloads that require callback evaluation or predicate execution in CMake script context.
- Depends on `BT<std::string>` declarations from `cmListFileCache.h` via forward declaration and `ToString` overload declaration, allowing joined backtrace-tagged strings to interoperate with plain list utilities.

## Integration Points

- `cmListCommand.cxx` uses this type as the execution engine for nearly every `list()` subcommand, especially indexing, joining, sublists, transforms, filtering, sorting, append/prepend, and string round-tripping.
- `cmListFileCache.cxx` uses `cmList` to expand semicolon-delimited strings into backtrace-carrying argument vectors via `cmExpandListWithBacktrace`.
- `cmLocalFastbuildGenerator.cxx` uses `cmList` to expand the `ADDITIONAL_CLEAN_FILES` property after generator-expression evaluation.
- Other CMake subsystems can choose either object-style `cmList` manipulation or the static adapters that populate plain `std::vector<std::string>` containers.

## Risks

- The API surface is large and heavily overloaded; misuse of `ExpandElements` defaults can silently change semantics from raw insertion to recursive semicolon splitting.
- Negative and out-of-range index handling is centralized but not visible in this header, so callers must rely on documented exceptions and CMake conventions rather than obvious local behavior.
- String-based `append`/`prepend` helpers intentionally bypass expansion and instead concatenate serialized list forms. Callers mixing these with element-wise APIs can create subtle differences in how embedded separators are interpreted.
- Predicate/comparator integration depends on `cmMakefile` callbacks whose validity is not checkable from this header alone, making runtime errors likely if script-side functions are malformed or omit required outputs.

## Test and Build Signals

- The file is header-only for a large portion of the API, so template compile coverage is an important signal; changes here affect many translation units.
- Exception contracts are explicitly documented on `sublist`, `get_items`, `insert_items`, `remove_items`, `filter`, and `transform`, signaling that regression tests should exercise invalid indices, invalid regexes, and malformed predicates.
- The presence of legacy adapters (`cmExpandList`, `cm::append`) indicates backward-compatibility pressure; build or test failures may surface outside direct `cmList` callers when these semantics change.
