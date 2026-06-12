# Research: sources/gcc/gcc/ipa-locality-cloning.h

## Purpose

`ipa-locality-cloning.h` is the minimal public declaration surface for GCC's locality-cloning partition plan. It defines the partition record shared with later LTO/WPA stages and exposes the global vector that the locality-cloning pass fills with partition assignments.

## Important APIs and Data Structures

- `struct locality_partition_def`
  - `part_id`
  - `vec<cgraph_node *> nodes`
  - `int insns`
- Convenience alias:
  - `typedef struct locality_partition_def *locality_partition`
- Shared pass result:
  - `extern vec<locality_partition> locality_partitions`

## Control Flow

- The header itself contains no executable logic, but it defines the data flow contract between the IPA locality-cloning pass and later consumers.
- `ipa-locality-cloning.cc` allocates `locality_partition_def` objects, pushes them into `locality_partitions`, and mutates:
  - `part_id` as the stable partition identifier
  - `nodes` as the set of functions/aliases/thunks assigned to that partition
  - `insns` as the running size budget metric
- Later partitioning stages read `locality_partitions` rather than recomputing locality decisions from scratch.

## Dependencies

- Depends on GCC vector support and `cgraph_node` being visible to translation units that include it.
- Intentionally avoids pulling in algorithmic helpers; the implementation details remain in `ipa-locality-cloning.cc`.

## Integration Points

- Serves as the shared type bridge between the planner (`ipa-locality-cloning.cc`) and WPA/LTO partitioning code that consumes the planned partitions.
- The `nodes` vector ties the abstract partition record directly to GCC's call-graph node objects, so downstream users can translate partition ids into actual symbol-placement actions.

## Risks

- The header is intentionally tiny, which keeps coupling low, but it also means invariants are implicit. Consumers must know that `insns` is approximate partition size, `nodes` may include non-primary symbols like aliases/thunks, and `part_id` is used as the membership token.
- Because `locality_partitions` is global mutable state, lifetime and cleanup discipline must be maintained by the implementation and its consumers.

## Test/Build Signals

- Main verification signal is structural: any change to the partition record layout will immediately affect all locality-cloning and WPA consumers at compile time.
- There are no assertions, dumps, or selftests in the header; runtime validation occurs in the implementation that populates and reads `locality_partitions`.
