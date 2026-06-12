# Research: sources/gcc/gcc/fortran/trans-types.cc

## Purpose
`trans-types.cc` is the main type-construction backend for gfortran. It discovers target-supported kinds, builds GCC `tree` types for Fortran scalar and aggregate types, materializes array descriptors, CFI descriptors, coarray helper records, function signatures, and derived/union type layouts, and caches those results for reuse during later lowering passes.

## Important APIs/Data Structures
- Global kind tables: `gfc_integer_kinds`, `gfc_logical_kinds`, `gfc_unsigned_kinds`, `gfc_real_kinds`, `gfc_character_kinds` plus parallel cached `tree` arrays such as `gfc_integer_types` and `gfc_complex_types`.
- Global backend type nodes: `gfc_array_index_type`, `gfc_array_range_type`, `gfc_character1_type_node`, `logical_type_node`, `gfc_charlen_type_node`, `gfc_float128_type_node`, `gfc_complex_float128_type_node`, and pointer helpers like `pvoid_type_node`.
- Descriptor caches: `gfc_array_descriptor_base`, `gfc_array_descriptor_base_caf`, `gfc_cfi_descriptor_base`, and the lazily built `dtype_type_node` plus `gfc_desc_dim_type`.
- Public entry points declared in `trans-types.h`: `gfc_init_kinds`, `gfc_init_types`, `gfc_init_c_interop_kinds`, `gfc_sym_type`, `gfc_get_function_type`, `gfc_get_array_type_bounds`, `gfc_get_nodesc_array_type`, `gfc_get_dtype`, `gfc_get_cfi_type`, `gfc_get_caf_vector_type`, and `gfc_get_caf_reference_type`.
- Language-specific array metadata lives in `TYPE_LANG_SPECIFIC` fields accessed through macros from `trans.h`, such as `GFC_TYPE_ARRAY_RANK`, `GFC_TYPE_ARRAY_DTYPE`, `GFC_TYPE_ARRAY_DATAPTR_TYPE`, and bound/stride slots.

## Control Flow
- Initialization begins with `gfc_init_kinds`, which scans target integer and floating modes, chooses Fortran kind numbers, records interop properties, and sets defaults like `gfc_default_*_kind`, `gfc_index_integer_kind`, `gfc_intio_kind`, and storage unit sizes.
- `gfc_init_c_interop_kinds` fills `c_interop_kinds_table` from `iso-c-binding.def`, mapping ISO C binding named constants to frontend kind numbers and Fortran base categories.
- `gfc_init_types` converts discovered kind metadata into actual GCC `tree` nodes, publishes them as `TYPE_DECL`s, initializes pointer helpers, chooses the descriptor index type, and establishes logical and character-length nodes used everywhere else in lowering.
- Symbol typing flows through `gfc_typenode_for_spec` and then `gfc_sym_type`. Those functions handle scalar kinds, character length lowering, `C_PTR`/`C_FUNPTR` remapping to pointer-compatible integer representations, by-reference dummy arguments, pointer/allocatable wrapping, descriptorless arrays, descriptor-based arrays, and bind(C) CFI descriptors.
- Array support splits in two paths: `gfc_get_nodesc_array_type` builds descriptorless packed/static array representations for local explicit-shape cases, while `gfc_build_array_type` and `gfc_get_array_type_bounds` build full descriptor records with `data`, `offset`, `dtype`, `span`, and `dim[]`.
- Derived type lowering is recursive in `gfc_get_derived_type`. It reuses canonical equal types when possible, breaks recursion through incomplete pointer components, builds component fields, handles coarray/class special cases, and finalizes the record with debug info emission.
- Procedure signature lowering in `gfc_get_function_type` derives return conventions, hidden character-length and coarray arguments, optional/VALUE markers, mixed-entry unions, and final `fn spec` attributes used by GCC alias and mod/ref analysis.

## Dependencies
- Relies heavily on GCC middle-end tree/type services: `make_node`, `build_decl`, `layout_type`, `build_pointer_type`, `build_function_type_vec`, `TYPE_*` and `DECL_*` accessors, plus `rest_of_type_compilation`.
- Uses gfortran frontend state from `gfortran.h` and `trans.h`, especially symbol/type metadata, class/coarray flags, namespace lists, and array-kind enums.
- Pulls descriptor debug helpers from `dwarf2out.h` via `array_descr_info`.
- Uses `iso-c-binding.def` as declarative input for C interoperability constants.
- Finishes with generated GC support include `gt-fortran-trans-types.h`, so field layout and globals are part of GCC’s GTY marking pipeline.

## Integration Points
- Every later lowering stage that asks for a type, symbol declaration, descriptor field layout, or function ABI shape depends on this file’s caches and builders.
- `trans-expr`, `trans-array`, and runtime-call lowering consume array descriptor shapes created here through the `GFC_TYPE_ARRAY_*` metadata.
- Debug info generation depends on `gfc_get_array_descr_info`, which interprets descriptor layouts in a form consumed by DWARF emission.
- ISO C interoperability, coarray runtime calls, class/vtab code, and OpenMP/OpenACC lowering all intersect here through specialized type constructors and ABI choices.

## Risks
- Descriptor layout is a cross-cutting ABI contract. Changes to field order, bounds semantics, or dtype contents require synchronized updates in descriptor accessors, initializers, runtime libraries, and debug emitters.
- The code explicitly documents array-offset overflow risk for very large bounds on 32-bit-style index arithmetic; the current descriptor scheme favors speed over fully overflow-robust indexing.
- Recursive derived types, abstract types with procedure-pointer components, and class/coarray hybrids have many special-case exits. Regressions are likely if a new attribute combination bypasses an existing recursion or canonicalization guard.
- Function type construction depends on matching hidden arguments with separate call-site builders. Divergence between `gfc_get_function_type` and call/declaration construction would produce ABI breakage that may only surface at runtime or link time.
- Several caches are keyed by rank/corank/restricted flags. Incorrect cache reuse would silently alias incompatible layouts.

## Test/Build Signals
- Build signal: this file is central enough that type mismatches tend to fail at compile time through GCC `tree` assertions, `gcc_assert`, or `gfc_internal_error`.
- Build signal: inclusion of `gt-fortran-trans-types.h` means GTY generation must stay consistent; stale or invalid GTY-visible globals break generator or collector builds.
- Runtime signal: descriptor and function ABI defects usually surface through libgfortran/coarray runtime misbehavior, wrong debug info, or incorrect array/class semantics rather than isolated unit-test failures.
- Coverage signal: useful regression areas are kind selection on unusual targets, bind(C) descriptors, character results, recursive derived types, assumed-rank/assumed-shape arrays, and coarray/class combinations.
