# Research: sources/gcc/gcc/cp/rtti.cc

## Purpose
`rtti.cc` implements GCC C++ front-end support for run-time type information. It covers three closely related responsibilities:

- building `typeid` expressions for both expressions and types;
- lowering `dynamic_cast` into either static conversions or calls into the ABI runtime (`__dynamic_cast`, `__cxa_bad_cast`, `__cxa_bad_typeid`);
- creating, caching, and eventually emitting ABI-compatible typeinfo objects and their internal pseudo-layouts.

The file exists because GCC cannot directly own the true runtime `std::type_info` class hierarchy definitions, but it still must lay out compatible objects and reference their vtables and names exactly as required by the C++ ABI.

## Important APIs and data structures
- `struct tinfo_s`: per-pseudo-typeinfo metadata, holding the compiler-internal record type, cached vtable expression, and ABI class name identifier.
- `enum tinfo_kind` and `tinfo_names[]`: classify the internal pseudo-RTTI layouts (`__type_info`, pointer/member-pointer, class, single-inheritance, VMI variants).
- `vec<tree, va_gc> *unemitted_tinfo_decls`: deferred queue of typeinfo declarations created during semantic analysis and finalized near end-of-translation.
- `vec<tinfo_s, va_gc> *tinfo_descs`: lazily populated catalog of compiler-internal pseudo typeinfo record layouts.
- `init_rtti_processing()`: initializes RTTI state for the translation unit.
- `build_typeid()`, `get_typeid()`, `get_tinfo_ptr_dynamic()`: semantic entry points for `typeid`.
- `build_dynamic_cast()` / `build_dynamic_cast_1()`: semantic lowering for `dynamic_cast`.
- `get_tinfo_decl()`, `get_tinfo_decl_direct()`: create or retrieve the backing `VAR_DECL` for a type’s typeinfo object.
- `emit_tinfo_decl()`, `emit_support_tinfos()`, `emit_support_tinfo_1()`: final emission path for typeinfo objects.
- Initializer helpers:
  - `tinfo_base_init()`
  - `generic_initializer()`
  - `ptr_initializer()`
  - `ptm_initializer()`
  - `class_initializer()`
  - `get_pseudo_ti_init()`

## Control flow
RTTI setup starts in `init_rtti_processing()`, which allocates the deferred declaration vector and creates the pseudo-typeinfo catalog lazily via `create_tinfo_types()`.

For `typeid`, `build_typeid()` first checks `typeid_ok_p()`, which enforces `-frtti` and verifies that `<typeinfo>` has introduced `std::type_info`. For polymorphic class expressions that do not resolve to a fixed type, it prepares a null check and asks `get_tinfo_ptr_dynamic()` to read the RTTI pointer from the vtable at ABI slot `-1`; otherwise it uses `get_tinfo_ptr()` for the static type. Null polymorphic glvalues lower to a conditional expression that throws `__cxa_bad_typeid`.

For `dynamic_cast`, `build_dynamic_cast_1()` validates target/source form, completeness, and cv-qualification rules. It tries a compile-time `lookup_base()` first; successful unambiguous accessible base conversions become `build_static_cast()`. Failing that, the path requires a polymorphic source. `dynamic_cast<void*>` uses `build_headof()` and null-guarding. Other dynamic casts assemble runtime arguments:

- source pointer/object address;
- source static typeinfo;
- target typeinfo;
- base relationship hint from `dcast_base_hint()`.

Those arguments feed an ABI call to `__dynamic_cast`. Reference casts wrap a null result in `throw_bad_cast()`, while pointer casts return a null-preserving converted pointer.

Typeinfo declaration creation is decoupled from emission. `get_tinfo_decl_direct()` allocates a `VAR_DECL`, records it as artificial/addressable/static, associates it with the source type through the mangled identifier, and pushes it into `unemitted_tinfo_decls`. The actual pseudo-layout is selected by `get_pseudo_ti_index()`, which distinguishes builtin, pointer, member-pointer, enum, function, array, single-inheritance class, and variable-multiple-inheritance class cases.

At end-of-translation, `emit_tinfo_decl()` decides whether a declaration is emitted locally, delegated to the runtime, or forced to internal linkage because the described type involves incompleteness. It then updates the declaration’s type if the class became complete later, builds the ABI-compatible constructor through `get_pseudo_ti_init()`, and finalizes it with `cp_finish_decl()`.

## Dependencies
The file depends heavily on GCC C++ front-end tree machinery from `cp-tree.h` and ABI/layout helpers such as:

- name mangling (`mangle_type_string`, `mangle_typeinfo_for_type`, `mangle_typeinfo_string_for_type`);
- class hierarchy queries (`TYPE_BINFO`, `BINFO_*`, `TYPE_POLYMORPHIC_P`);
- semantic builders (`build_cxx_call`, `cp_build_addr_expr`, `cp_convert`, `build_static_cast`);
- declaration and linkage management (`pushdecl_top_level_and_finish`, `set_linkage_according_to_type`, `import_export_decl`, `mark_used`);
- vtable access (`build_vtbl_ref`, `get_vtable_decl`, `TARGET_VTABLE_DATA_ENTRY_DISTANCE`).

It also integrates with target hooks and ABI knobs such as `targetm.cxx.library_rtti_comdat()` and `targetm.emit_support_tinfos()`.

## Integration points
- C++ expression semantics: `build_typeid()` and `build_dynamic_cast()` are direct semantic hooks used when parsing/lowering those operators.
- Runtime ABI: emits and references `__dynamic_cast`, `__cxa_bad_cast`, `__cxa_bad_typeid`, and ABI class names like `__class_type_info`.
- Vtable generation and class metadata: RTTI objects embed vtable pointers and base-class descriptors derived from `BINFO`.
- End-of-file finalization: deferred emission depends on `at_eof` behavior and the translation unit cleanup pass walking `unemitted_tinfo_decls`.
- Runtime-library build mode: `emit_support_tinfos()` detects whether libsupc++ support objects are being built and eagerly emits fundamental typeinfos in that mode.

## Risks
- ABI fragility: `get_tinfo_desc()` manually constructs pseudo-layouts that must stay byte-compatible with runtime definitions.
- Late completeness transitions: typeinfo declarations may start as generic class RTTI and require relayout later once inheritance is known.
- Incomplete-type linkage: `involves_incomplete_p()` changes visibility/emission decisions late, which is easy to regress.
- `dynamic_cast` correctness depends on subtle distinctions among static accessibility, polymorphism, null-preservation, and runtime base hints.
- The code relies on magic ABI offsets in vtables (`-1` RTTI, `-2` offset-to-top), which are target- and ABI-sensitive.

## Test/build signals
- The file contains many internal consistency assertions (`gcc_assert`, `gcc_checking_assert`) around pseudo-type indexes, alias-set matching, and descriptor growth.
- User-facing diagnostics are embedded for missing `<typeinfo>`, `-fno-rtti`, incomplete types, invalid cast forms, and impossible `dynamic_cast` cases.
- `emit_support_tinfos()` explicitly supports runtime-library builds and target-requested extra RTTI objects, which is a strong build-system integration signal.
- Alignment handling in `emit_tinfo_decl()` references `DATA_ABI_ALIGNMENT`, indicating backend-sensitive code generation behavior that should be validated on multiple targets.
