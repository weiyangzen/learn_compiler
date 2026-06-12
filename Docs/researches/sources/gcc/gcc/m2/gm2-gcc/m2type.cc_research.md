# Research: sources/gcc/gcc/m2/gm2-gcc/m2type.cc

## Purpose
`m2type.cc` is the main GNU Modula-2 type-construction and type-query module over GCC trees. It initializes base/system types, builds arrays, sets, subranges, enums, records, pointers, function types, constructors, and declaration wrappers, and exposes many canonical type queries used by the rest of the frontend.

## Important APIs/data structures
- Large module-global type cache of `tree` nodes for Modula-2 scalar, fixed-width, complex, set, pointer-derived, ISO, and helper types.
- Constructor management:
  - `struct_constructor`
  - `top_constructor`
  - APIs for start/add/end of array, record, and set constructors
- Array canonicalization cache:
  - `array_desc`
  - `list_of_arrays`
- Function-type assembly state:
  - `param_type_list`
- Major API families:
  - initialization: `m2type_InitBaseTypes`, `m2type_InitSystemTypes`
  - array/subrange/set building
  - enum/record/union building
  - function type building
  - default type declarations and declaration finishing
  - scalar/type query getters for nearly all frontend-visible primitive types
  - constructor helpers and string/real constant builders
  - alignment/packing helpers
  - signed/unsigned type mapping helpers
  - GCC strict-type-equivalence policy for assignment/copy logic

## Control flow
- Initialization path:
  - `m2type_InitBaseTypes` initializes the type universe, calls `m2block_init`, builds builtin Modula-2 scalar/fixed-width types, initializes builtins/exceptions/expressions unless `PPOnly` is set.
  - `m2type_InitSystemTypes` derives `WORD`, `BYTE`, `LOC`, and `off_t`-like system types.
- Array path:
  - `m2type_BuildStartArrayType` and `m2type_BuildEndArrayType` use `gm2_canonicalize_array` to ensure stable canonical nodes by frontend type id and index type.
  - `m2type_BuildArrayIndexType` coerces bounds to Modula-2 integer type and errors on overflow.
- Set path:
  - `build_bitset_type` and `m2type_BuildSetTypeFromSubrange` currently collapse many set representations to unsigned integer types when `broken_set_debugging_info` is enabled.
  - Constructor helpers store set bytes/elements in `struct_constructor`.
- Function-type path:
  - `m2type_InitFunctionTypeParameters` resets `param_type_list`
  - `m2type_BuildProcTypeParameterDeclaration` appends parameter types, optionally by reference
  - `m2type_BuildEndFunctionType` finalizes the function type list, handles varargs, and wraps it in a pointer type
- Record/enum path:
  - `gm2_start_enum` / `gm2_finish_enum` and `gm2_start_struct` / `m2type_BuildEndRecord` encapsulate GCC type finishing and debug output setup.
- Constructor path:
  - `push_constructor`/`pop_constructor` manage nested constructor frames
  - array/record/set element builders fill `constructor_elements`
  - end-builders create `build_constructor` trees and mark them constant/static
- Declaration path:
  - `gm2_finish_decl` is the central finisher for vars, functions, and type decls, including layout, constant-size checks, decl compilation, and local declaration handling.
- Compatibility path:
  - `m2type_IsGccStrictTypeEquivalent` recursively decides whether direct assignment is safe or whether statement lowering should copy by field / memcpy / strncpy instead.

## Dependencies
- Depends on most of the gm2 frontend support stack: `m2assert`, `m2block`, `m2builtins`, `m2convert`, `m2decl`, `m2except`, `m2expr`, `m2linemap`, `m2tree`, `m2treelib`, `m2options`, and `m2configure`.
- Deeply tied to GCC tree/type/layout internals and backend-supported modes.

## Integration points
- `m2statement.cc` relies on this module for type queries, range/boolean helpers, assignment compatibility, and size computations.
- `m2pp.cc` uses the getter APIs to print recognizable Modula-2 type names.
- Parser/semantic layers depend on this file as the canonical builder for almost every nontrivial type shape in the frontend.

## Risks
- The module is highly stateful and central; incorrect initialization ordering would corrupt much of the frontend.
- `broken_set_debugging_info` forces fallback set representations, trading semantic fidelity in debug info for practicality.
- Array canonicalization depends on frontend type ids and index nodes; bugs there would cause type aliasing or duplication.
- Several APIs expose raw mutable GCC trees directly, so downstream modules can accidentally violate invariants.
- The implementation is sensitive to GCC internal API changes, especially layout, type modes, and decl compilation.

## Test/build signals
- Build signals include successful GTY generation (`gt-m2-m2type.h`) and compatibility with current GCC internals.
- Runtime signals include successful initialization of the Modula-2 type universe, correct layout of arrays/records/enums, and correct assignment/copy lowering downstream.
