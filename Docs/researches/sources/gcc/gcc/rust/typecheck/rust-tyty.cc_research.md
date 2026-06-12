# Research: sources/gcc/gcc/rust/typecheck/rust-tyty.cc

## Purpose
Implements the core Rust `TyTy` type hierarchy for GCC Rust: base type metadata, structural equality, bound compatibility, destructive resolution of placeholders/projections/params, cloning and monomorphized cloning, generic substitution for composite types, and concrete node classes for ADTs, tuples, functions, references, pointers, arrays, const generics, projections, trait objects, closures, and more.

## Important APIs/Data Structures
- Type metadata and utilities:
  - `TypeKindFormat::to_string`
  - `is_primitive_type_kind`
  - `BaseType` constructors and state: `kind`, `ref`, `ty_ref`, `orig_ref`, `combined`, `ident`, and inherited `TypeBoundsMappings`
- `BaseType` behavioral core:
  - `satisfies_bound`, `bounds_compatible`, `inherit_bounds`
  - `get_root`, `destructure`, `monomorphized_clone`
  - `contains_infer`, `is_concrete`, `has_substitutions_defined`, `needs_generic_substitutions`, `get_subst_argument_mappings`
- Structural members:
  - `StructFieldType`
  - `VariantDef`
- Substitution-bearing types:
  - `ADTType`
  - `FnType`
  - `ProjectionType`
  - `ClosureType` (with declared substitution support but unimplemented substitution body)
- Other major node classes:
  - `TupleType`, `FnPtr`
  - `ReferenceType`, `PointerType`
  - `ParamType`, `ConstParamType`, `ConstValueType`, `ConstInferType`, `ConstErrorType`
  - `OpaqueType`, `PlaceholderType`, `DynamicObjectType`

## Control Flow
- Base type resolution:
  - `destructure()` repeatedly resolves `ParamType`, const declarations, `PlaceholderType`, `ProjectionType`, and in the const overload also `OpaqueType`, stopping at a concrete/non-forwarding node or recursion-depth limit.
  - `get_root()` peels reference/pointer/slice shells to the underlying element/root type.
- Bounds:
  - `satisfies_bound()` first checks explicitly attached bounds, then probes realized trait impls/builtin traits through `Resolver::TypeBoundsProbe`.
  - If the matching bound comes from an impl block, it also verifies associated type items by querying each impl item type and comparing it against the expected predicate item type.
  - `bounds_compatible()` aggregates unsatisfied predicates and emits a combined `E0277` if requested.
- Cloning/monomorphization:
  - `clone()` is implemented per concrete type and usually preserves `ref`/`ty_ref`.
  - `monomorphized_clone()` destructures first, then recursively clones container members using `TyVar::monomorphized_clone()` or equivalent deep copies, while preserving substitution metadata on ADTs/functions.
- Substitution:
  - ADTs/functions/projections clone themselves, assign fresh type refs, store `used_arguments`, then fill declared substitution params via `SubstitutionParamMapping::fill_param_ty`.
  - Composite members are rewritten either by direct parameter replacement or by recursive `Resolver::SubstMapperInternal::Resolve` calls.
  - Tuples, arrays, slices, references, pointers, and function pointers substitute field/base/element/result `TyVar` entries covariantly through `TyVar::subst_covariant_var`.
- Type-specific behavior:
  - `FnType::handle_substitions()` substitutes return type and parameter list after updating generic params.
  - `ClosureType::setup_fn_once_output()` resolves `fn_once` lang items and installs the closure result type into the associated output item.
  - `ParamType::resolve()` follows chains of param-to-param bindings until a stable or non-param target is found.
  - `PlaceholderType` uses `TypeCheckContext` associated-type mappings as its resolution mechanism.
  - `ProjectionType::handle_substitions()` clones the projection, registers it as an implicit type in context, fills its generic params, then rewrites the base type.
  - `DynamicObjectType::get_object_items()` collects object-safe function items from all trait-object bounds and their supertraits.

## Dependencies
- Includes `rust-tyty-subst.h`, `rust-tyty-visitor.h`, HIR map/type-bound/trait resolver headers, `rust-substitution-mapper.h`, `rust-type-util.h`, and GCC tree/fold/pretty-print interfaces.
- Relies on `Resolver::TypeCheckContext`, `Resolver::TypeBoundsProbe`, `Resolver::SubstMapperInternal`, `Resolver::TraitResolver`, `Analysis::Mappings`, and compile-time const facilities.

## Integration Points
- This file is the concrete implementation backing almost every other typecheck file in the listed subset.
- Call checking depends on `FnType`, `FnPtr`, `ADTType`, `VariantDef`, and `BaseType::monomorphized_clone()`.
- Bounds resolution, placeholder/projection lookup, and substitution all feed back into the global `TypeCheckContext`.
- Variance analysis traverses these nodes via `accept_vis` and `SubstitutionRef` metadata.
- Trait object lowering and closure trait integration depend on the bound and associated-type hooks implemented here.

## Risks
- The file is large and stateful, mixing structural type logic with context mutation, lang-item lookup, and substitution; regression surface is broad.
- `FnPtr::is_equal()` appears inverted for return types: it returns `false` when return types are equal, suggesting a likely bug in pointer-function equality.
- `ClosureType::handle_substitions()` is `rust_unreachable()`, so any future path that tries to substitute closures directly will crash.
- Several substitution paths clone nodes but preserve old `ref` values on inner members while changing only `ty_ref`; identity-sensitive passes must be consistent about which ID they inspect.
- `destructure()` and `ParamType::resolve()` rely on loop guards and pointer equality to avoid infinite recursion; malformed cycles could still produce subtle behavior.
- Dynamic-object equality ignores ordering of bounds but requires pairwise match by search, which is potentially expensive and sensitive to bound canonicalization.

## Test/Build Signals
- No standalone tests in this file.
- Strong signals include successful generic instantiation, correct trait-bound enforcement, placeholder/projection resolution, trait object method set construction, and stable equality/subtyping behavior across many Rust frontend tests.
