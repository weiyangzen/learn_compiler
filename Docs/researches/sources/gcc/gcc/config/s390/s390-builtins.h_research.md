# Research: sources/gcc/gcc/config/s390/s390-builtins.h

## Purpose

This header is the shared schema for S/390 builtin handling. It exists specifically so both the backend builtin implementation and the frontend-side C builtin support can talk about the same builtin type IDs, builtin function IDs, overload IDs, operand-flag tables, and declaration arrays without pulling in RTL-only machinery.

## Important APIs/Data Structures

The file is dominated by enum and table declarations generated from `.def` files:

- `enum s390_builtin_type_index`, `enum s390_builtin_fn_type_index`, and `enum s390_builtin_ov_type_index` are produced from `s390-builtin-types.def` and define stable indices into target builtin type tables.
- `enum s390_builtins`, `enum s390_overloaded_builtins`, and `enum s390_overloaded_builtin_vars` are produced from `s390-builtins.def` and partition builtin IDs into plain builtins, overloaded builtin entry points, and concrete overloaded variants.
- `MAX_OV_OPERANDS` fixes the maximum operand count for overloaded builtin signature descriptors.
- `s390_builtin_types`, `s390_builtin_fn_types`, and `s390_builtin_decls` are GCC `tree` arrays holding registered types and builtin declarations.
- `bflags_builtin`, `opflags_builtin`, `bflags_overloaded_builtin`, `bflags_overloaded_builtin_var`, and `opflags_overloaded_builtin_var` are flag tables indexed by the generated enums.
- `bflags_for_builtin(int)` and `opflags_for_builtin(int)` are the only executable logic in the file. They decode a function code into the appropriate flag table and guard impossible ranges with `gcc_unreachable()`.

The offset macros are also important:

- `S390_OVERLOADED_BUILTIN_OFFSET`
- `S390_OVERLOADED_BUILTIN_VAR_OFFSET`
- `S390_ALL_BUILTIN_MAX`

They define the packed numeric layout used by `s390_builtin_decls` and the flag helpers.

## Control Flow

Runtime control flow is minimal. The main behavior is established at preprocessing time:

1. The file repeatedly redefines `DEF_*` macros.
2. It includes `s390-builtin-types.def` and `s390-builtins.def` multiple times.
3. Each inclusion emits a different enum or table declaration depending on the active macro definitions.

At runtime, only the inline helpers execute. They branch on the builtin code range and route the lookup to the correct flags table. Overloaded builtin entry points and overloaded builtin variants intentionally live in separate numeric regions, so the helper logic can distinguish them cheaply.

## Dependencies

This header depends on GCC frontend data structures and on external generated inventories:

- GCC `tree` support and GTY marking, because the exported arrays are garbage-collected `tree` objects.
- `s390-builtin-types.def` for type indices and overloaded signature layouts.
- `s390-builtins.def` for builtin IDs and overload variant inventories.
- `gcc_unreachable()` for range checking in the inline flag helpers.

It deliberately avoids RTL-specific structures so it can be included from frontend code such as `s390-c.cc`.

## Integration Points

This file is the contract between S/390 builtin registration and S/390 frontend builtin resolution:

- Backend builtin setup populates `s390_builtin_types`, `s390_builtin_fn_types`, and `s390_builtin_decls`.
- Frontend overload resolution code uses the enum spaces and flag tables to map overloaded names to concrete builtin variants.
- Any code that receives a numeric builtin function code can use `bflags_for_builtin` and `opflags_for_builtin` without needing to know which enum range it came from.

The comments explicitly name `s390-builtins.cc` and `s390-c.cc` as the intended consumers.

## Risks

- The file relies on tightly synchronized numeric layouts across enums, offset macros, declaration arrays, and flag tables. A mismatch would silently corrupt builtin dispatch.
- Because the tables are generated from repeated `.def` inclusion, an edit to `s390-builtins.def` or `s390-builtin-types.def` can affect multiple enum spaces at once.
- `bflags_for_builtin` and `opflags_for_builtin` assume overloaded entry points and overloaded variants occupy disjoint ranges. Changing the packing scheme would break those helpers.
- `MAX_OV_OPERANDS` is a hard limit for overloaded signature descriptions. New overload families with more operands would require coordinated updates.

## Test/Build Signals

- Successful compilation requires the repeated `.def` expansions to stay internally consistent; enum/table size mismatches should surface quickly at compile time.
- Link-time or startup failures in builtin registration would show up if the declared global arrays are not defined consistently elsewhere.
- Frontend builtin resolution failures, especially for overloaded vector intrinsics, are a strong behavioral signal because those paths depend directly on the enum IDs and flag tables declared here.
- Garbage-collection annotations on the `tree` arrays are also a build hygiene signal; removing them would risk latent frontend GC bugs rather than immediate syntax failures.
