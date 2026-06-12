# Research: sources/gcc/gcc/fortran/trans.h

## Purpose
`trans.h` is the central interface and shared data-contract header for gfortran lowering. It defines the key translation state structs, language-specific `tree` metadata layout, array/class/coarray enums, and the broad function surface used across the `trans-*` lowering files.

## Important APIs/Data Structures
- `stmtblock_t`: opaque statement accumulator with `head` and `has_scope`, used pervasively to build scoped and unscoped statement lists.
- `gfc_se`: the core expression-lowering state, carrying pre/post/final blocks, result expression, character length, class metadata, descriptor/pointer preferences, temporary-forcing flags, and scalarization links.
- Coarray enums: `gfc_coarray_regtype`, `gfc_coarray_deregtype`, `gfc_caf_ref_type_t`, `gfc_caf_array_ref_t`, `gfc_structure_caf_mode_t`.
- Scalarization types: `gfc_array_info`, `gfc_ss_type`, `gfc_ss_info`, `gfc_ss`, `gfc_loopinfo`.
- Cleanup wrapper: `gfc_wrapped_block` for init/code/cleanup composition.
- Language-specific GCC metadata:
  - `struct lang_type` stores Fortran array rank/corank, bounds, strides, size, offset, dtype, data-pointer type, debug base decls, nonrestricted variant, and coarray token/offset.
  - `struct lang_decl` stores saved descriptors, assigned-goto metadata, coarray hidden arguments, and scalar attribute flags.
- Macro layer exposing that metadata: `GFC_DESCRIPTOR_TYPE_P`, `GFC_ARRAY_TYPE_P`, `GFC_CLASS_TYPE_P`, `GFC_TYPE_ARRAY_*`, `GFC_DECL_*`, and dtype field indexes like `GFC_DTYPE_ELEM_LEN`.
- Extensive function declarations spanning class handling, expression conversion, block management, declaration emission, runtime calls, allocation/deallocation, module generation, OpenMP/OpenACC hooks, and runtime decl externs.

## Control Flow
- This header establishes the state machine other lowering files follow rather than implementing it directly.
- Expression lowering convention: initialize a `gfc_se`, let `gfc_conv_*` fill `pre`, `expr`, `post`, optionally attach `finalblock`, then merge those blocks into statement-level lowering.
- Scalarization convention: build `gfc_ss` chains from expressions, organize them inside `gfc_loopinfo`, and translate array expressions through loop-driven substitution.
- Array/descriptor convention: store all Fortran-specific shape information in `lang_type`, then access it exclusively through macros and helper functions rather than raw tree field traversal.
- Cleanup convention: build code with `gfc_wrapped_block` when init and cleanup must surround an existing body.

## Dependencies
- Depends on GCC `tree` infrastructure, prediction enums from `predict.h`, and frontend semantic types like `gfc_expr`, `gfc_symbol`, `gfc_component`, `gfc_namespace`, and `symbol_attribute`.
- Serves as the shared contract among many implementation files: `trans.cc`, `trans-types.cc`, `trans-expr.cc`, `trans-array.cc`, `trans-stmt.cc`, `trans-openmp.cc`, and others.
- Runtime extern declarations connect the frontend directly to libgfortran and coarray runtime entry points.

## Integration Points
- This is the dominant cross-file header for the lowering stage. Most `trans-*` implementation files depend on these structs, macros, and prototypes.
- The `lang_type`/`lang_decl` layout forms an ABI inside the frontend: `trans-types.cc` writes it, while expression, array, debug, and runtime-call code read it.
- Runtime decl externs let lowering code synthesize direct calls without duplicating signatures in every translation unit.
- OpenMP/OpenACC declarations expose parallel lowering hooks while keeping the shared tree metadata model consistent.

## Risks
- `trans.h` is the densest coupling point in the lowering subsystem. Changes to struct layout, bit flags, or metadata macros can break many files at once and may fail semantically rather than syntactically.
- The header mixes frontend contracts with runtime ABI declarations. An incorrect prototype here can yield subtly wrong calls that still compile.
- `lang_type` and `lang_decl` are effectively serialized assumptions about how Fortran-specific metadata is attached to GCC trees. Any unsynchronized producer/consumer change is high risk.
- The number of feature-specific flags inside `gfc_se` and related structs indicates accumulated semantics; adding new behavior without understanding flag interactions can cause hidden regressions.

## Test/Build Signals
- Build signal: because this header is included nearly everywhere in lowering, signature or struct-field mistakes usually cause widespread compile errors.
- Integration signal: many semantic regressions only emerge through end-to-end frontend tests, especially array scalarization, finalization, coarray runtime interaction, and class polymorphism.
- Maintenance signal: successful bootstrap/regtest coverage is especially important after edits here, since compile-time success alone does not validate metadata-consumer agreement.
