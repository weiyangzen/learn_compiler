# Research: sources/gcc/gcc/alias.h

## Purpose
`alias.h` is the exported interface for GCC's alias-analysis implementation in `alias.cc`. It exposes alias-set creation/query APIs, TBAA helpers, and selected memory-reference predicates to the rest of the compiler.

## Important APIs/Data Structures
- Alias-set lifecycle and queries:
  - `new_alias_set`
  - `get_alias_set`
  - `get_deref_alias_set`
  - `get_varargs_alias_set`
  - `get_frame_alias_set`
- TBAA/path helpers:
  - `component_uses_parent_alias_set_from`
  - `ends_tbaa_access_path_p`
  - `reference_alias_ptr_type`
  - `reference_alias_ptr_type_1`
  - `alias_ptr_types_compatible_p`
  - `refs_same_for_tbaa_p`
  - `mems_same_for_tbaa_p`
  - `view_converted_memref_p`
- Alias-set relation predicates:
  - `alias_set_subset_of`
  - `record_alias_subset`
  - `record_component_aliases`
  - `alias_sets_conflict_p`
  - `alias_sets_must_conflict_p`
  - `objects_must_conflict_p`
- RTL memory predicate:
  - `nonoverlapping_memrefs_p`
- Debug/diagnostic export:
  - `dump_alias_stats_in_alias_c`
- Constant `ALIAS_SET_MEMORY_BARRIER` for forcing conflicts.

## Control Flow
- The header itself contains no executable logic; its control role is to define the boundary between alias clients and `alias.cc`.
- Callers typically:
  - derive alias sets for trees or dereferences,
  - record subset/component relations while building types,
  - query conflict/overlap predicates during optimization,
  - optionally dump stats for debugging.

## Dependencies
- Depends on GCC core type declarations already visible to includers, especially `tree`, `rtx`, `alias_set_type`, and `FILE`.
- It does not include implementation headers itself, so it assumes inclusion from translation units that already have GCC core headers loaded.

## Integration Points
- Included by passes that assign or inspect MEM alias sets.
- Connects tree-level TBAA logic with RTL-level disambiguation via `nonoverlapping_memrefs_p` and TBAA-equivalence helpers.
- Provides the alias barrier constant used to model memory-ordering boundaries without inventing ad hoc MEM patterns.

## Risks
- Because the header is thin and relies on ambient GCC types, incorrect include ordering can surface as compile-time fragility.
- The interface mixes tree, RTL, and debug facilities in one header, so consumers can easily take stronger dependencies on alias internals than intended.
- `reference_alias_ptr_type_1` is intentionally exposed even though it mutates a `tree *`, which is easy to misuse if callers do not understand the normalization contract.

## Test/Build Signals
- Standard guarded header with `#ifndef GCC_ALIAS_H`.
- No selftests or inline assertions here; correctness signals come from the implementation and its clients.
- The presence of `dump_alias_stats_in_alias_c` indicates a supported debug/observability pathway for the exported API.
