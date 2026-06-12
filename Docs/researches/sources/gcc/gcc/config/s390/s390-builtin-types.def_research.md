# Research: sources/gcc/gcc/config/s390/s390-builtin-types.def

## Purpose
`s390-builtin-types.def` is the type-definition catalog used by the S/390 backend to declare builtin scalar, pointer, vector, opaque-vector, distinct, overloaded, and function-signature types. It is data-oriented source that feeds GCC’s builtin-registration machinery rather than executable runtime logic.

## Important APIs/Data Structures
- Helper macros used to compress repetitive signature definitions:
  - `DEF_FN_TYPE_0` through `DEF_FN_TYPE_5`
- Core type-definition families:
  - `DEF_TYPE` for scalar and base builtin types such as `BT_INT`, `BT_UINT128`, `BT_DBL`, `BT_VOID`
  - `DEF_VECTOR_TYPE` for normal vector types like `BT_V16QI`, `BT_V2DI`, `BT_V2DF`, `BT_UV4SI`
  - `DEF_POINTER_TYPE` for pointers to the builtin scalar/vector bases
  - `DEF_DISTINCT_TYPE` for logically separate but representation-compatible types such as `BT_BINT`, `BT_BLONGLONG`
  - `DEF_OPAQUE_VECTOR_TYPE` for opaque vector categories like `BT_OV4SI` and `BT_BV2DI`
  - `DEF_FN_TYPE_*` for explicit builtin function prototypes
  - `DEF_OV_TYPE` for overloaded builtin signatures
- Central backing array:
  - all `DEF_FN_TYPE_*` macros reference `s390_builtin_types[...]`, so the surrounding consumer is expected to have populated that array before or during expansion.

## Control Flow
- There is no direct control flow in the file itself. Instead, GCC includes this definition file from other S/390 builtin-registration code with macros such as `DEF_TYPE`, `DEF_FN_TYPE`, and `DEF_OV_TYPE` already defined.
- Inclusion expands into:
  - creation of the base builtin type table,
  - registration of vector and opaque-vector variants,
  - registration of a large set of function signatures and overloaded signatures for S/390-specific builtins.
- The ordering matters: later function and overload definitions reference earlier scalar/vector type identifiers.

## Dependencies
- Depends completely on the includer to define macros like `DEF_TYPE`, `DEF_VECTOR_TYPE`, `DEF_POINTER_TYPE`, `DEF_FN_TYPE`, and `DEF_OV_TYPE`.
- References GCC global type nodes such as `double_type_node`, `integer_type_node`, `intTI_type_node`, `c_uint64_type_node`, and `void_type_node`.
- Assumes a surrounding `s390_builtin_types` table indexed by the `BT_*` enum values used here.

## Integration Points
- Feeds the S/390 builtin subsystem that registers backend-specific intrinsics and overloaded builtins.
- Encodes the type universe needed for scalar, vector, and transaction/vector-style builtins without hardcoding type construction in imperative C++.
- Provides a stable declarative interface between type-table creation and builtin declaration code elsewhere in the S/390 backend.

## Risks
- The file is large and repetitive, so accidental duplication, ordering mistakes, or mismatched type identifiers are plausible maintenance hazards.
- Because it is macro-expanded data, errors may surface far from this file with confusing diagnostics in the includer context.
- Many builtin signatures encode vector widths and signedness precisely; a single wrong `BT_*` choice could mis-type an intrinsic while still compiling.
- Overloaded-type definitions (`DEF_OV_TYPE`) depend on consumers interpreting them consistently with the non-overloaded function-type table.

## Test/Build Signals
- Primary signal is successful expansion in the S/390 builtin-registration compilation units.
- Useful validation should include:
  - compile-time registration of all builtin type IDs,
  - frontend tests for representative builtins across scalar, vector, and overloaded forms,
  - checks that pointer/vector widths line up with the intended S/390 ABI and vector ISA,
  - duplicate/missing signature detection where possible.

