# Research: sources/gcc/gcc/lto/lto-partition.h

## Purpose
`lto-partition.h` is the narrow interface for GCC's LTO partition planner. It exposes the partition record layout, the global partition list, and the public entry points that `lto.cc` and related WPA code use to build and clean up `ltrans` units.

## Important APIs/Data Structures
- `struct ltrans_partition_def`
  - `lto_symtab_encoder_t encoder`: symbol/body membership for the partition.
  - `const char *name`: human-readable partition label, often derived from input file names or symbol names.
  - `int insns`: estimated instruction count used by partition sizing heuristics.
  - `int symbols`: number of symbols currently assigned.
  - `hash_set<symtab_node *> *initializers_visited`: recursion guard for initializer scanning.
- `typedef struct ltrans_partition_def *ltrans_partition`: opaque-by-convention pointer alias used everywhere else in the LTO code.
- `extern vec<ltrans_partition> ltrans_partitions`: global partition inventory.
- Exported planner/cleanup routines:
  - `lto_1_to_1_map`
  - `lto_max_map`
  - `lto_cache_map`
  - `lto_balanced_map`
  - `lto_locality_map`
  - `lto_promote_cross_file_statics`
  - `free_ltrans_partitions`
  - `lto_promote_statics_nonwpa`

## Control Flow
The header itself has no executable logic, but it defines the lifecycle expected by its callers:
1. A WPA driver chooses one mapping routine.
2. That routine populates the global `ltrans_partitions`.
3. Follow-up code may promote statics or stream partitions using the embedded encoders.
4. `free_ltrans_partitions` releases the container-side bookkeeping after streaming.

Because the structure fields are public, the implementation and its callers share a mutable data contract rather than an encapsulated API.

## Dependencies
- `lto_symtab_encoder_t` from the LTO streamer/symbol-table layer.
- `symtab_node` and `hash_set` for tracking initializer walks.
- GCC's `vec<>` container for the exported partition list.

## Integration Points
- `lto.cc` relies on the exported mapping routines when selecting WPA partition mode and on `free_ltrans_partitions` after stream-out.
- `lto-partition.cc` fills and mutates every field in `ltrans_partition_def`.
- Streaming code and partition dump logic read `encoder`, `name`, and `insns` directly, so field shape is part of a broader internal ABI.

## Risks
- The struct is shared by raw pointer, with no ownership annotations. Encoder lifetime and `initializers_visited` cleanup depend on disciplined caller behavior.
- Any field layout change is high-impact because multiple source files access the struct directly.
- The global `ltrans_partitions` vector makes partition planning inherently stateful; reentrancy is not part of this contract.

## Test/Build Signals
- This header contributes mostly compile-time signals: type or field mismatches would break `lto-partition.cc` and `lto.cc` builds immediately.
- Runtime validation is delegated to the implementation, which uses checking asserts around encoder state and partition counts.
- The presence of distinct exported mapping functions mirrors user-selectable partitioning modes, indicating that mode-specific LTO tests indirectly validate this interface.
