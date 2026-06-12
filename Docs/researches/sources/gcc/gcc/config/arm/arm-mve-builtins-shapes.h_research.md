# Research: sources/gcc/gcc/config/arm/arm-mve-builtins-shapes.h

## Purpose
This header is the shape catalog for Arm MVE ACLE builtins. It does not implement behavior itself; it declares the named `function_shape` singletons that describe how builtin families appear at the language level, including arity, suffix visibility, overload rules, and argument checking strategy.

## Important APIs/Data Structures
- `namespace arm_mve::shapes`: owns the exported shape pointers.
- `extern const function_shape *const ...`: one declaration per signature family, such as `binary`, `load`, `store`, `vcvt`, `vpsel`, and `vshlc`.
- The naming convention comments matter because the identifiers are semantic categories rather than instruction names. Generic names like `unary` and `ternary` mean the same shape can be reused across many builtin groups.

## Control Flow
- There is no executable control flow in this header.
- The declared shape objects are consumed later by the MVE builtin registration machinery, especially the `function_group_info.shape` field and `function_shape::build/resolve/check` virtual calls described in `arm-mve-builtins.h`.
- During builtin registration, a function group points at one of these shape singletons, and the chosen shape drives overload generation and semantic validation.

## Dependencies
- Depends on the `function_shape` type being defined before inclusion, which comes from `arm-mve-builtins.h`.
- Uses only declarations and namespaces, so it is intentionally light-weight and safe to include from implementation files that need the shape inventory.

## Integration Points
- Included by `arm-mve-builtins.cc`, which uses the shape pointers while registering the builtin function groups.
- Indirectly paired with `arm-mve-builtins.def` and `arm-mve-builtins-base.def`: those files describe what builtin groups exist, while this header provides the reusable signature logic those groups attach to.

## Risks
- Declaration/definition drift is the main risk: if a shape is declared here but not defined in the corresponding implementation unit, registration will fail at link time.
- Shape misuse is another risk: attaching the wrong shape to a builtin group would not look suspicious at declaration time but would change overload resolution, immediate checking, and generated symbol names.
- The file is effectively part of a contract with `function_shape`; incompatible changes to that class ripple into every declared singleton here.

## Test/Build Signals
- Header guard `GCC_ARM_MVE_BUILTINS_SHAPES_H` prevents duplicate declarations.
- The large, explicit declaration list is a build-time completeness signal: newly added shape implementations usually need a matching declaration here to become reusable across the MVE builtin tables.
- Because the file is declaration-only, failures usually appear as compile or link errors rather than runtime misbehavior.
