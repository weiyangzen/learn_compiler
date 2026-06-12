# Research: sources/gcc/gcc/d/types.cc

## Purpose
`types.cc` lowers D frontend `Type` AST nodes into GCC `tree` types. It defines layout helpers for arrays, aggregates, bit-fields, enums, delegates, classes, and functions, manages type qualifiers/variants, and finalizes recursive aggregate layouts. It is the core D-type-to-GCC-type conversion layer.

## Important APIs/data structures
- Scalar helpers: `d_unsigned_type`, `d_signed_type`, `same_type_p`, `valist_array_p`, and `get_object_type`.
- Construction helpers: `make_array_type`, `make_struct_type`, `insert_type_modifiers`, `insert_aggregate_field`, `insert_aggregate_bitfield`, `finish_aggregate_type`, and `finish_aggregate_mode`.
- Aggregate-layout helpers: `layout_aggregate_members`, `layout_aggregate_type`, `fixup_anonymous_offset`, `finish_incomplete_fields`, and `merge_aggregate_types`.
- `class TypeVisitor : public Visitor`: the main dispatcher for all D `Type` subclasses.
- Entry point `build_ctype(Type *t)`.

## Control flow
`build_ctype` is demand-driven. If `t->ctype` is unset, it either builds the naked/unqualified type directly or strips qualifiers, builds the base type once, and then recreates the requested const/shared/inout variant with `insert_type_modifiers`.

`TypeVisitor` then maps each D type category:
- Basic types go directly to GCC builtin scalar/complex/character nodes.
- Pointers build `build_pointer_type(next)`.
- Dynamic arrays and associative arrays become small record types with ABI-defined fields.
- Static arrays use `make_array_type`, including zero-length special handling and `void[]`-as-byte-array treatment.
- Vectors become GCC vector types over the element ctype.
- Functions build the parameter list, inject the hidden `_arguments` parameter for D variadics, honor `noreturn`, and attach calling-convention attributes.
- Delegates become a two-field record of context pointer plus function pointer.
- Enums either reuse/clone the base type, create a scoped `ENUMERAL_TYPE`, or map special `__c_*` opaque enums to target C equivalents.
- Structs and classes allocate the GCC aggregate node early for self-reference, merge with existing ODR-equivalent aggregates when needed, then lay out members and finalize size/alignment.

Aggregate layout is multi-stage. `layout_aggregate_members` walks D members, handling fields, tuple expansions, anonymous structs/unions, attribute wrappers, template mixins, and namespaces. Fields are inserted at frontend-computed offsets. `finish_aggregate_type` later sets total size/alignment, lays out each field now that referenced types may be complete, repairs bit-field types when layout narrows them, computes record mode, propagates properties to variants, and resolves forward references via `finish_incomplete_fields`.

Classes have extra flow in `layout_aggregate_type`: base classes are laid out first, `__vptr` and optional monitor fields are added for root object/interface cases, interface vptr slots are inserted, and virtual methods from the class vtable are chained into `TYPE_FIELDS` after layout so debug/introspection data can see them.

## Dependencies
- D type/declaration system from `dmd/mtype.h`, `dmd/aggregate.h`, `dmd/enum.h`, `dmd/attrib.h`, and `dmd/target.h`.
- GCC type/layout APIs from `tree.h`, `stor-layout.h`, `langhooks.h`, `target.h`, and `attribs.h`.
- D backend helpers from `d-tree.h` and `d-target.h` for declarations, attributes, language-specific type payloads, and class binfo construction.

## Integration points
- Central dependency of nearly every other D backend file: expression lowering, runtime helper declaration building, TypeInfo generation, and module metadata all call `build_ctype` or aggregate helpers.
- Integrates with DMD semantic layout decisions by trusting frontend-provided field offsets, aggregate sizes, and alignments.
- Class layout integrates with vtable generation and BINFO construction used later by debug info and dispatch logic.
- Enum lowering integrates with target C ABI through the `__c_*` special-enum mapping path.

## Risks
- Recursive aggregate completion is delicate. The forward-reference mechanism in `finish_incomplete_fields` and the early `ctype` assignment for self-referential structs/classes are easy places for latent ICEs or wrong layout.
- The file relies on frontend-computed offsets and sizes while also asking GCC to layout fields; drift between those models can corrupt ABI silently.
- `merge_aggregate_types` performs ODR-style reuse based on mangled names and can turn frontend duplication issues into confusing backend sharing.
- Special cases like zero-length arrays, `void` static arrays, D variadics, and anonymous aggregates all have custom ABI behavior that is easy to regress.
- Bit-field repair after `layout_decl` is subtle and target-sensitive, especially for ImportC-originated declarations.

## Test/build signals
- Every D compilation unit exercises this file, but high-value coverage comes from structs/classes with inheritance, interfaces, anonymous unions, tuples, bit-fields, special enums, D variadics, delegates, and recursive aggregate types.
- Regressions often appear as ABI mismatches, bad debug info, wrong field offsets, return-passing convention changes, or downstream optimizer/backend crashes.
- Cross-checking generated layouts against druntime/ABI expectations and C interop tests is especially important.
