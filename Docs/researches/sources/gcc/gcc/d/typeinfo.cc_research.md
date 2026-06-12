# Research: sources/gcc/gcc/d/typeinfo.cc

## Purpose
`typeinfo.cc` builds D RTTI and class metadata objects for GDC. It creates layout-compatible internal `TypeInfo`/`ClassInfo` record types, synthesizes or references frontend declarations for all required TypeInfo classes, emits initializers for `TypeInfoDeclaration` and `TypeInfo_Class`, and provides helper entry points used whenever code generation needs a runtime `typeid` object or C++ RTTI wrapper.

## Important APIs/data structures
- `enum tinfo_kind`: classifies which internal TypeInfo layout a D `Type*` needs.
- `tinfo_types[TK_END]`: cached internal record types for `TypeInfo`, `TypeInfo_Class`, `TypeInfo_Array`, etc., including `__cpp_type_info_ptr`.
- `create_tinfo_types` and `create_frontend_tinfo_types`: initialize internal layouts and ensure frontend class declarations exist, falling back to compiler-generated stubs when `object.d` declarations are missing.
- `have_typeinfo_p`: decides whether runtime-provided TypeInfo classes are usable.
- `class TypeInfoVisitor`: constructs the initializer payload for each concrete TypeInfo/ClassInfo object.
- `layout_typeinfo`, `layout_classinfo`, and `layout_classinfo_interfaces`: emit initializer structures and, for classes, extend the base `TypeInfo_Class` record with interface/vtable payloads.
- `base_vtable_offset`: computes offsets for interface vtable blocks packed after the main classinfo fields.
- `get_typeinfo_decl`, `get_classinfo_decl`, `get_cpp_typeinfo_decl`: lazily create the backing VAR_DECLs.
- `check_typeinfo_type`, `build_typeinfo`, and `create_typeinfo`: public entry points used by lowering when RTTI is required.

## Control flow
Initialization starts with `create_tinfo_types`, which records the `object` module and builds internal POD-compatible layouts for `TypeInfo` and `TypeInfo_Class`. When actual frontend declarations are needed, `create_frontend_tinfo_types` ensures every relevant TypeInfo class symbol exists, generating temporary compiler-only classes if the runtime did not provide them.

When a specific D type needs RTTI, `create_typeinfo` first canonicalizes/merges the type, normalizes associative arrays, and allocates the appropriate `TypeInfoDeclaration` subclass based on `get_typeinfo_kind`. That declaration is cached on `type->vtinfo`. `get_typeinfo_decl` then creates or returns the backing VAR_DECL, while `layout_typeinfo` dispatches the declaration into `TypeInfoVisitor` to build the record initializer.

`TypeInfoVisitor` has specialized visit methods for each TypeInfo flavor. They all start by laying out the TypeInfo-class vtable/monitor base, then append type-specific fields such as pointee TypeInfo, enum member type/name/init, array element type, function/delegate deco strings, associative-array equality/hash hooks, struct postblit/hash/cmp/toString hooks, tuple element arrays, or full class metadata. For class info, the visitor emits initializer bytes, class name, class vtable, interface descriptors, base class pointer, destructor/invariant/default ctor hooks, flags, RTInfo pointer, and extra interface vtables packed after the named fields.

Class/interface metadata needs a dynamic record type because interface arrays and interface vtables are variably sized. `layout_classinfo_interfaces` clones the base `TypeInfo_Class` type and appends trailing array/vtable fields at exact offsets mirrored by `base_vtable_offset`. `get_classinfo_decl` uses this widened type when declaring the symbol.

For C++ classes, `get_cpp_typeinfo_decl` and `layout_cpp_typeinfo` emit a small wrapper object whose payload is a pointer to the C++ `type_info`, but whose vtable identity is the D runtime class `__cpp_type_info_ptr` so exception matching can distinguish it.

## Dependencies
- D frontend type and declaration system from `dmd/*`, especially `typinf.h`, `mtype.h`, `aggregate.h`, `template.h`, and `target.h`.
- GCC tree/layout infrastructure from `tree.h`, `stor-layout.h`, `fold-const.h`, `toplev.h`, and `diagnostic.h`.
- D backend helpers from `d-tree.h`, `d-frontend.h`, and `d-target.h` for declarations, vtables, type conversion, and thunk generation.
- Runtime ABI expectations from `object.d`, `rt/typeinfo`, and the C++ EH/runtime ABI.

## Integration points
- Strongly coupled to `types.cc` for exact aggregate/array/class layouts and to `runtime.cc` for runtime-visible `TypeInfo`/`ClassInfo` types.
- Consumed by expression and statement lowering whenever `typeid`, class metadata, associative arrays, array ops, `new`, `delete`, or EH need RTTI.
- Interacts with D semantic state: some struct TypeInfo members trigger `semanticTypeInfoMembers`, and missing runtime declarations lead to compiler-generated stubs.
- The generated classinfo objects integrate with virtual dispatch tables and interface thunk generation.

## Risks
- This file is heavily ABI-sensitive. Field order, sizes, and trailing interface/vtable packing must match druntime exactly.
- It handles incomplete or missing runtime declarations by generating temporary classes, which is pragmatic but increases the chance of partial metadata that only fails later.
- The logic for class/interface vtable offsets is duplicated conceptually between `base_vtable_offset`, `layout_classinfo_interfaces`, and `TypeInfoVisitor::layout_base_vtable`; they must stay in sync.
- RTTI-disabled and missing-`object.TypeInfo` modes are partially supported with diagnostics, but many code paths still assume the surrounding runtime types are initialized.
- C++ RTTI wrapping depends on backend/target C++ mangling hooks and exception personality expectations.

## Test/build signals
- D features using `typeid`, class inheritance, interfaces, associative arrays, struct postblit/hash/cmp hooks, and exceptions exercise this file.
- ABI regressions show up as runtime crashes, bad dynamic cast/type comparisons, incorrect interface dispatch, or EH catch mismatches.
- Good validation includes RTTI-enabled and `-fno-rtti` diagnostics, class/interface hierarchy tests, and cross-language exception tests for C++ interop.
