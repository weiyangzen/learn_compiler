# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-simple-path.h

## Purpose
This header defines a minimal HIR simple-path representation: a path reduced to mapping-bearing segments, a top-level mapping, and a source location. It serves as the lightweight target form for path conversions when generic/function syntax is absent.

## Important APIs/Data Structures
`SimplePathSegment` stores only `Analysis::NodeMapping`.
`SimplePath` stores a vector of `SimplePathSegment`, a path-level `NodeMapping`, and `location_t`.
The class provides `create_empty`, `is_error`, `get_mappings`, and `get_locus`.

## Control Flow
There is no complex control flow here. The data structure is immutable after construction except through normal object copying and moving. Error handling is encoded structurally: `create_empty` returns an empty-segment path backed by `NodeMapping::get_error`, and `is_error` treats an empty segment list as invalid.

## Dependencies
The header depends only on `rust-hir-map.h`, which supplies `Analysis::NodeMapping` and related common definitions.

## Integration Points
`rust-hir-path.h` and `rust-hir-visibility.h` use `SimplePath` as the reduced form for path conversions and visibility restrictions.
It acts as a boundary type between richer HIR path nodes and consumers that only need namespace structure without generic arguments.

## Risks
The representation intentionally omits segment names, so it cannot stand alone for all semantic uses; consumers must understand that it is a reduced path form.
`is_error` is tied to `segments.empty()`, so an empty but otherwise meaningful path shape is impossible to represent distinctly.

## Test/Build Signals
This is a compact header with no direct tests. Its correctness is mostly validated transitively by code that converts richer paths into simple paths and then consumes them for visibility or name resolution tasks.
