# Research: sources/gcc/gcc/config/arm/arm_mve_builtins.def

## Purpose
`arm_mve_builtins.def` is the master builtin inventory for ARM MVE intrinsics. It declares hundreds of vector, scalar-reduction, predicated, immediate, narrowing/widening, floating-point, polynomial, saturating, and carry/borrow operations through macro families.

## Important APIs/Data Structures
- The file is entirely declarative and built from macro invocations such as `VAR1`, `VAR2`, `VAR3`, `VAR4`, and `VAR5`.
- Family tags encode operand shape and signedness semantics, for example `UNOP_NONE_NONE`, `BINOP_UNONE_UNONE_UNONE`, `TERNOP_PRED_NONE_NONE_PRED`, and `QUADOP_NONE_NONE_NONE_NONE_PRED`.
- Type tokens such as `v16qi`, `v8hi`, `v4si`, `v2di`, `v8hf`, `v4sf`, and predicate types like `v16bi` encode the operand/result modes.
- The inventory spans scalar-predicate creators (`vctp*q`), arithmetic/logical operations, reductions, converts, complex arithmetic, predicated `_m` variants, immediate shift/insert forms, load/store-related narrowing helpers, and carry/borrow operations such as `vadcq_*` and `vsbcq_*`.

## Control Flow
- The file has no local executable logic; control comes from how includers define `VARn`.
- The list is organized broadly by arity and operation family: unary groups first, then binary, ternary, quad-operand/predicated variants, and a small tail of scalar helper forms.
- Predicated `_m` forms appear alongside or after their unpredicated counterparts, enabling consumers to construct overload and namespace tables from one ordered source list.

## Dependencies
- Requires includers to define the `VAR1` through `VAR5` macros they need.
- Depends on shared understanding of family tags, type tokens, and naming conventions in the MVE builtin implementation.
- Conceptually depends on `arm_mve.h`/`arm_mve_types.h` for public exposure and on backend instruction patterns for lowering.

## Integration Points
- This file is the natural bridge between compiler-internal builtin registration and the public MVE header machinery.
- The pragma in `arm_mve.h` likely consumes metadata derived from this table.
- CDE MVE vector builtins in `arm_cde_builtins.def` are related but intentionally separate, indicating multiple ordered builtin inventories coexist for ARM vector features.

## Risks
- The table is extremely large and repetitive, making accidental omissions, duplicate names, or wrong family/type encodings difficult to audit manually.
- Many names differ only by signedness, predicate mode, immediate suffixes, or lane width; small token mistakes can misregister a large class of intrinsics.
- Because this is macro data rather than typed code, syntax may be valid while semantics are wrong.

## Test/Build Signals
- Build-time macro expansion will catch malformed entries but not most semantic mismatches.
- Broad MVE intrinsic compilation coverage is required, including signed/unsigned, float, predicated, immediate, widening/narrowing, and reduction categories.
- Overload-resolution and namespace tests are especially important because the file is effectively the canonical name/type matrix for MVE.
