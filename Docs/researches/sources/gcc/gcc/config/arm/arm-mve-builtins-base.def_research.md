# Research: sources/gcc/gcc/config/arm/arm-mve-builtins-base.def

## Purpose
This `.def` file is the declarative inventory of Arm MVE builtin families. Each entry names a builtin base, assigns it a function shape, constrains its supported type classes, and specifies its predication regime. It is the catalog consumed by the MVE builtin generation machinery.

## Important APIs/data structures
- `DEF_MVE_FUNCTION(name, shape, types, preds)` is the core record format.
- `REQUIRES_FLOAT` toggles whether later declarations in the inclusion stream require floating-point availability.
- Shape names such as `binary`, `load_ext`, `ternary_n`, `vcvt`, and `store_scatter_base` connect directly to `arm-mve-builtins-shapes.cc`.
- Type groups like `all_integer`, `integer_16_32`, `poly_8_16`, and `reinterpret_integer` restrict legal suffix combinations.
- Predication groups such as `mx_or_none`, `m_or_none`, `p_or_none`, `z_or_none`, and `none` determine whether overloaded and expanded forms include inactive vectors or predicates.

## Control flow
The file has no direct runtime control flow. Its entries are re-included by generator macros elsewhere to instantiate builtin groups, declarations, resolver tables, and function-base registrations. Its order and naming therefore drive code generation in other compilation units.

## Dependencies
- Inclusion context must define `DEF_MVE_FUNCTION` and any support macros like `REQUIRES_FLOAT`.
- Shape names must match declarations exported by the MVE shape layer.
- Type and predication group names must match tables in the broader MVE builtin infrastructure.

## Integration points
- Bridges the abstract builtin taxonomy to concrete shape builders and expansion objects.
- Works with `arm-mve-builtins-base.h`/`.cc` by ensuring every declared builtin base has a matching `function_base`.
- Determines which overloaded forms the ARM C frontend can later resolve through the MVE resolver.

## Risks
- A typo in a shape, type group, or predication group can break generation far from the declaration site.
- Duplicate builtin names or inconsistent shape/type pairings can create ambiguous or impossible overload sets.
- `REQUIRES_FLOAT` state is implicit and lexical, so misplacement affects all following entries until reset.

## Test/build signals
- Build errors often emerge when inclusion sites expand this file into missing symbols or invalid tables.
- ACLE MVE intrinsic availability tests and overload-resolution tests are the primary behavioral validation.
