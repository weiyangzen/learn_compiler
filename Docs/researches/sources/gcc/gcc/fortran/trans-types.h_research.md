# Research: sources/gcc/gcc/fortran/trans-types.h

## Purpose
`trans-types.h` is the public interface for the gfortran type-lowering backend. It exposes the global type nodes, kind initialization entry points, array/descriptor builders, symbol-to-type conversion helpers, and ABI-related queries implemented primarily in `trans-types.cc`.

## Important APIs/Data Structures
- Extern backend type nodes: `gfc_array_index_type`, `gfc_array_range_type`, `gfc_character1_type_node`, `pvoid_type_node`, `prvoid_type_node`, `ppvoid_type_node`, `pchar_type_node`, `gfc_float128_type_node`, `gfc_complex_float128_type_node`, `logical_type_node`, `logical_true_node`, `logical_false_node`, `gfc_charlen_type_node`.
- Backend capability flags: `gfc_real16_is_float128` and `gfc_real16_use_iec_60559`.
- `enum gfc_packed` encodes descriptorless array layout strategy: `PACKED_NO`, `PACKED_PARTIAL`, `PACKED_FULL`, `PACKED_STATIC`.
- Core constructor/query APIs: `gfc_init_kinds`, `gfc_init_types`, `gfc_init_c_interop_kinds`, `gfc_sym_type`, `gfc_typenode_for_spec`, `gfc_get_function_type`, `gfc_type_for_size`, `gfc_type_for_mode`.
- Array/descriptor APIs: `gfc_get_array_type_bounds`, `gfc_get_nodesc_array_type`, `gfc_get_dtype_rank_type`, `gfc_get_dtype`, `gfc_get_cfi_type`, `gfc_get_caf_vector_type`, `gfc_get_caf_reference_type`.
- Structural helpers: `gfc_add_field_to_struct`, `gfc_finish_type`, `gfc_copy_dt_decls_ifequal`, `gfc_return_by_reference`, `gfc_is_nodesc_array`.

## Control Flow
- This header does not implement logic, but it defines the lifecycle expected by its consumers: initialize kinds, initialize types, then query or build symbol/array/function types during translation.
- Callers typically start from semantic metadata (`gfc_symbol`, `gfc_typespec`, `gfc_array_spec`) and route through `gfc_sym_type`, `gfc_typenode_for_spec`, or `gfc_get_function_type`.
- Array-related callers choose between `gfc_get_nodesc_array_type` and `gfc_get_array_type_bounds` based on whether a descriptor is required; the `gfc_packed` enum gives that decision a compact ABI-visible contract.

## Dependencies
- Depends on definitions from `gfortran.h` and GCC `tree` infrastructure already visible to includers.
- Uses frontend types such as `gfc_symbol`, `gfc_typespec`, `gfc_array_spec`, `gfc_charlen`, and `gfc_actual_arglist`.
- Assumes consumers also understand language-specific array metadata macros from `trans.h`, even though those macros are not declared here.

## Integration Points
- Included by translation units that need backend type construction, especially expression lowering, array lowering, statement lowering, and declaration emission.
- Provides the minimal cross-file contract that keeps descriptor construction, function ABI selection, and symbol typing consistent across the frontend.
- Exposed helpers like `gfc_type_for_size` and `gfc_type_for_mode` also support GCC language hooks that ask the frontend for a type matching a machine mode or precision.

## Risks
- Because this header defines the callable surface of the type backend, declaration drift against `trans-types.cc` would create compile failures or, worse, incorrect defaults from C++ overload resolution.
- The `gfc_packed` and return-by-reference APIs encode ABI-sensitive decisions. Misuse by callers can produce mismatched declaration/call lowering even if the code compiles.
- Global type nodes are mutable shared state. Any caller using them before `gfc_init_types` would observe partially initialized backend state.

## Test/Build Signals
- Build signal: this header is included widely, so signature changes ripple quickly through the frontend at compile time.
- Integration signal: successful compilation of the gfortran frontend plus runtime execution of array, character, bind(C), and coarray tests implicitly validates that callers and implementations still agree on these interfaces.
- Maintenance signal: when new descriptor forms or ABI cases are added in `trans-types.cc`, missing declarations here should be caught immediately by frontend build failures.
