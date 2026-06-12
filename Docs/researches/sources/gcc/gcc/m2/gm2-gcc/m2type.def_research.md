# Research: sources/gcc/gcc/m2/gm2-gcc/m2type.def

## Purpose
`m2type.def` is the large Modula-2 definition module for the frontend’s type-construction subsystem implemented in `m2type.cc`.

## Important APIs/data structures
- Defines opaque `Constructor = ADDRESS`.
- Exposes a broad foreign surface covering:
  - range checks and range builders
  - constructor lifecycle for arrays/records/sets
  - pointer, set, enum, record, union, subrange, and function type builders
  - type initialization (`InitBaseTypes`, `InitSystemTypes`)
  - declaration helpers
  - primitive and fixed-width type getters
  - alignment/packing helpers
  - signedness and equivalence queries
- The procedure inventory shows that this definition module is effectively the public type API for the Modula-2 frontend.

## Control flow
- No executable logic is present.
- The interface encodes several staged protocols:
  - constructor start -> add elements -> end
  - function-type parameter reset -> add params -> start/end function type
  - start type/record/enum -> finish type/record/enum

## Dependencies
- Depends on `m2type.cc` for implementation and on many foreign GCC types (`tree`, `location_t`) and C string types.

## Integration points
- This is the main Modula-2-facing contract for type lowering.
- Its breadth shows that higher-level Modula-2 code performs substantial direct orchestration of GCC tree types through this boundary.

## Risks
- The foreign surface is extremely wide, so interface drift is a serious maintenance risk.
- Several names preserve historical spelling such as `Varient` and `usesvarags`, which can propagate confusion but must remain ABI/API stable.
- Opaque constructor handles rely on strict lifecycle discipline from callers.

## Test/build signals
- Build signal is successful code generation/linkage for many imported procedures.
- Runtime signal is broad: almost any nontrivial type construction in the frontend depends on this interface behaving correctly.
