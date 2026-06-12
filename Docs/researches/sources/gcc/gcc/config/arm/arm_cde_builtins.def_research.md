# Research: sources/gcc/gcc/config/arm/arm_cde_builtins.def

## Purpose
`arm_cde_builtins.def` is the builtin definition table for Arm CDE intrinsics. It compresses scalar, register, MVE vector, and predicated variants into macro-generated entries with explicit immediate-range metadata and side-effect flags.

## Important APIs/Data Structures
- `CDE_VAR2` is a local helper that expands a logical builtin into paired `si` and `di` forms.
- Family tags include `CX_IMM`, `CX_UNARY`, `CX_BINARY`, `CX_TERNARY`, and predicated forms like `CX_UNARY_UNONE`.
- Immediate-range constants come from `arm.h`: `ARM_CCDE_CONST_*`, `ARM_VCDE_CONST_*`, and `ARM_MVE_CDE_CONST_*`.
- Each `VAR1` entry also carries an `ECF_CONST` flag, indicating constant/side-effect properties expected by the consumer.

## Control Flow
- The file first defines `CDE_VAR2`, then emits paired scalar and register-based builtin entries for `cx*` and `vcx*` forms.
- It then emits MVE vector entries at the end, followed by predicated MVE vector entries.
- A prominent comment states that MVE intrinsics must appear last, with `vcx1q` first and predicated forms after unpredicated ones, because another component uses this ordering for overload resolution.

## Dependencies
- Requires the includer to define `VAR1`.
- Depends on immediate-limit macros from `arm.h`.
- Depends on consumer understanding of the abstract family tags and `ECF_CONST`.

## Integration Points
- The comment explicitly names `arm_resolve_overloaded_builtin` as an ordering-sensitive consumer.
- `arm_cde.h` provides the user-facing macro names that correspond to the builtin inventory listed here.
- Backend builtin registration and overload-resolution code likely include this file multiple times with different `VAR1` expansions.

## Risks
- Ordering is semantically significant here, not just cosmetic.
- Because vector and predicated sections are used for overload inference, inserting entries in the wrong place can silently corrupt resolution logic.
- The compact macro format hides a lot of semantic detail; incorrect immediate-limit constants or family tags could misclassify builtins broadly.

## Test/Build Signals
- Compilation-time macro-expansion tests would catch gross syntax issues but not ordering regressions.
- Targeted overload-resolution tests are important, especially around `vcx1q` and predicated MVE forms.
- Tests should also verify immediate-operand diagnostics align with the `ARM_*CDE_CONST_*` ranges referenced here.
