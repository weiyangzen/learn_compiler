# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-shapes.cc

## Purpose
This file is the central shape engine for AArch64 SVE and SME ACLE builtins. It translates compact shape/signature descriptions into concrete builtin overload sets, and it also provides the overload-resolution and argument-checking logic that maps a user call onto a specific builtin instance. In practice, this is the file that turns declarative builtin metadata into front-end visible function families.

## Important APIs/Data Structures
- `build_const_pointer`, `za_group_is_pure_overload`, and `apply_predication` are low-level helpers for synthesizing parameter lists and accounting for governing predicates and merge operands.
- `parse_element_type`, `parse_type`, `parse_count`, and `parse_signature` implement a mini signature DSL. The DSL encodes scalar/vector/tuple/pointer/enum forms and derived element-width transforms such as half, quarter, wide, signed, and unsigned variants.
- `build_one`, `build_all`, `build_32_64`, `build_sv_index`, `build_sv_offset`, `build_v_base`, `build_vs_index`, and `build_vs_offset` are the main instance-generation helpers. They expand one declarative group entry into many mode/type/group/predicate variants.
- `nonoverloaded_base` and `overloaded_base<EXPLICIT_MASK>` are the two main shape base classes. They define whether type suffixes appear explicitly in names and provide the interface for `build`, `resolve`, and `check`.
- The `SHAPE(NAME)` macro emits one singleton shape object and exports it through `aarch64_sve::shapes`.
- Hundreds of `*_base` and `SHAPE(...)` definitions encode reusable overload families such as `binary`, `ternary`, gather/scatter loads/stores, ZA slice operations, reductions, lane forms, conversions, and immediate forms.

## Control Flow
The file has two main phases. First, the builder path parses compact signatures and emits concrete builtin instances. `build_all` iterates predicates, group suffixes, and type suffix lists, then `build_one` constructs a `function_instance`, parses its return and argument types, applies predication rules, and passes the result to `function_builder::add_unique_function`.

Second, the resolver path runs when an overloaded intrinsic call must be disambiguated. Each shape-specific `resolve` method checks arity and argument classes using `function_resolver`, infers vector/scalar/pointer/tuple types, constrains immediates where needed, and finally calls `resolve_to` or related helpers. Optional `check` methods then enforce range rules such as lane bounds, ZA tile counts, or immediate-width restrictions.

## Dependencies
- Internal GCC front-end and RTL infrastructure: `tree`, `gimple`, `rtl`, `insn-codes.h`, `optabs.h`.
- SVE builtin metadata and type tables from `aarch64-sve-builtins.h` and `aarch64-builtins.h`.
- Public shape declarations from `aarch64-sve-builtins-shapes.h`.
- Many external helpers are assumed rather than defined here, especially `function_builder`, `function_instance`, `function_resolver`, `function_checker`, suffix tables, and ACLE type registries.

## Integration Points
- `aarch64-sve-builtins-shapes.h` exposes the singleton `function_shape` pointers declared by this file.
- Definition files such as the SME `.def` file bind builtin names to shapes declared here.
- Implementation files such as `aarch64-sve-builtins-sme.cc` and `aarch64-sve-builtins-sve2.cc` rely on these shapes to define call signatures, overload behavior, predication layout, group suffix handling, and argument validation.
- The generated shape singletons are part of the AArch64 builtin registration pipeline; without them, declarative builtin definitions cannot be expanded into callable front-end builtins.

## Risks
- The signature DSL is dense and highly implicit. A small format-string mistake can silently create wrong pointer qualifiers, tuple widths, or scalar/vector kinds.
- Predication handling is subtle, especially around merge operands and SME ZA forms. Changes in `apply_predication` can shift parameter ordering and break overload resolution or code generation.
- Many shape classes depend on consistent suffix metadata. If type/group/mode tables drift, resolution failures may appear far from the underlying cause.
- Immediate and lane checks are distributed across many shape-local `check` methods, which increases the risk of inconsistent validation between related intrinsics.

## Test/Build Signals
- This file is compile-time critical: it defines exported `shapes::*` symbols and uses pervasive `gcc_assert`/`gcc_unreachable`, so mismatches tend to surface quickly during compiler builds or bootstrap runs.
- The sheer number of `SHAPE(...)` registrations is itself a build signal; missing one breaks downstream builtin registration.
- There are no direct tests in the file, so confidence depends on higher-level ACLE intrinsic tests, overload-resolution coverage, and successful generation/use of builtin families in the AArch64 front end.
