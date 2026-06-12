# Research: sources/gcc/gcc/config/aarch64/aarch64-builtins.h

## Purpose
This header declares the qualifier system and type metadata that the AArch64 builtin implementation uses to describe AdvSIMD/ACLE operand shapes. It provides the stable interface between declarative builtin tables and the implementation in `aarch64-builtins.cc`.

## Important APIs/Data Structures
- `enum aarch64_type_qualifiers`: bitmask taxonomy for operand/result properties such as unsignedness, pointerness, constness, immediate-operand semantics, mode remapping, polynomial lanes, lane-index validation classes, and modal FP8 handling.
- `enum aarch64_simd_type`: generated enumeration of internal AdvSIMD types from `aarch64-simd-builtin-types.def`, ending at `ARM_NEON_H_TYPES_LAST`.
- `struct aarch64_simd_type_info`: immutable metadata describing each internal SIMD type's enum tag, internal name, ABI mangling string, machine mode, and qualifier class.
- `struct aarch64_simd_type_info_trees`: GC-managed storage for the corresponding `tree` nodes (`itype` and `eltype`), intentionally split from the immutable metadata to avoid stale static values across repeated libgccjit runs.
- Extern declarations for `aarch64_simd_types[]` and `aarch64_simd_types_trees[]`.

## Control Flow
There is no executable control flow in this header; its role is declarative. Consumers include the header, expand the generated SIMD type enumeration, and use the qualifier bits plus type metadata to build builtin function signatures, validate argument classes, and attach ABI mangling to user-visible vector types. The split between static metadata and GC'd trees determines lifecycle: compile-time constants stay resident, while frontend `tree` nodes can be collected and reinitialized safely.

## Dependencies
- Depends on generated `aarch64-simd-builtin-types.def` entries via the `ENTRY` macro pattern.
- Assumes GCC types such as `tree` and `machine_mode` are available from including translation units.
- The GC annotation `GTY(())` ties the tree-bearing struct into GCC's garbage collector.

## Integration Points
- `aarch64-builtins.cc` consumes the qualifier bits to construct function signatures, choose scalar versus vector element types, and classify immediates/lane operands during validation and expansion.
- The mangling strings in `aarch64_simd_type_info` are used to distinguish official AAPCS64 AdvSIMD types from arbitrary `vector_size` user types during name mangling.
- Frontends and libgccjit rely on the `aarch64_simd_type_info_trees` separation to avoid invalid static tree pointers across repeated compiler invocations in one process.

## Risks
- Qualifier bits combine orthogonal concepts in one enum, so accidental overlap or misuse would corrupt both type construction and call validation.
- The generated enum order must stay aligned with `aarch64_simd_types[]` and any table lookups indexed by `aarch64_simd_type`; skew would mis-map machine modes and mangling names.
- The libgccjit note is critical: collapsing the immutable metadata and GC-managed trees back into one structure would reintroduce lifetime bugs on repeated runs.

## Test/Build Signals
- This header's correctness is signaled indirectly by successful builtin registration, correct mangled names for official AdvSIMD types, and stable behavior under repeated libgccjit use.
- Compile failures or ICEs around `aarch64-simd-builtin-types.def`, type indexing, or GC tracing would point back to this interface layer.
