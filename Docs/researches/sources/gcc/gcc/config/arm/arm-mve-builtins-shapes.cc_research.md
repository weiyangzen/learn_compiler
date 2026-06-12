# Research: sources/gcc/gcc/config/arm/arm-mve-builtins-shapes.cc

## Purpose
This file defines the signature-generation and overload-resolution layer for Arm MVE intrinsics. It turns abstract builtin groups into concrete overloaded and non-overloaded function declarations, and it resolves user calls back to the right suffix/predicate/mode-specific builtin form.

## Important APIs/data structures
- Parsing helpers `parse_element_type`, `parse_type`, and `parse_signature` interpret compact signature strings like `v0,v0,s0` into GCC `tree` types.
- Builder helpers `apply_predication`, `build_one`, `build_all`, and `build_16_32` instantiate all valid combinations for a builtin group.
- Utility helpers `long_type_suffix` and `half_type_suffix` implement width-changing type inference.
- Base classes:
  - `nonoverloaded_base` for always-explicit forms.
  - `overloaded_base<EXPLICIT_MASK>` for forms whose overloaded spelling omits some type suffixes.
- A large set of shape classes (`binary_def`, `load_def`, `store_scatter_base_def`, `vcvt_def`, `viddup_def`, etc.) each defines:
  - `build(...)` for declaration generation,
  - `resolve(...)` for overloaded call inference,
  - optional `check(...)` for immediate-range or structural validation.
- `SHAPE(NAME)` exports each shape singleton into `arm_mve::shapes`.

## Control flow
- Declaration generation starts with a `function_group_info`, iterates permitted predicates and type rows, parses the compact signature, and inserts implicit inactive/predicate arguments where required.
- Overload resolution is shape-specific but usually follows a pattern: validate argument count, infer vector/pointer/scalar types, enforce relations between arguments, then resolve to a concrete mode/type form.
- Immediate-sensitive shapes run extra `check(...)` logic after resolution, enforcing ranges such as lane indices, shift widths, and scatter-base offsets.
- Some shapes intentionally share overloaded spellings across multiple mode suffixes, using `explicit_mode_suffix_p` and `skip_overload_p` to collapse naming.

## Dependencies
- Depends on the broader MVE builtin framework for `function_builder`, `function_resolver`, `function_checker`, type suffix tables, predication enums, and vector type registries.
- Uses GCC `tree` APIs for type construction and validation.
- Must remain synchronized with function-base semantics in `arm-mve-builtins-base.cc` and with declarations in `arm-mve-builtins-base.def`.

## Integration points
- This is the core interface contract between user-facing ACLE intrinsics and backend lowering objects.
- The ARM frontend relies on the declarations and resolution logic produced here when resolving overloaded MVE calls.
- Signature strings here encode memory types and tuple/vector structure assumptions that expansion code later depends on.

## Risks
- Compact signature strings are powerful but opaque; a one-character mistake can generate a wide set of wrong declarations.
- Resolver logic is distributed across many shape classes, so consistency across related forms depends on disciplined parallel maintenance.
- Shared overloaded spellings across modes/predicates are subtle and can easily introduce ambiguity or misresolution.

## Test/build signals
- Intrinsic declaration tests, overload-resolution diagnostics, and immediate-range negative tests directly validate this file.
- Wrong-code bugs can arise if resolver inference picks a valid but unintended form, so both positive and negative ACLE tests matter.
