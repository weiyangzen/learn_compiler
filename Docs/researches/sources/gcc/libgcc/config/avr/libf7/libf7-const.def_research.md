# Research: sources/gcc/libgcc/config/avr/libf7/libf7-const.def

## Purpose
This file is LIBF7’s master constant and coefficient database. It uses repeated `F7_CONST_DEF(...)` invocations under `#if defined(F7MOD_...)` filters to describe named scalar constants and function-specific polynomial/rational coefficients for logarithmic, exponential, trigonometric, hyperbolic, and inverse-trigonometric approximations.

## Important APIs/Data Structures
- Primary macro record format: `F7_CONST_DEF(NAME, FLAGS, M6, M5, M4, M3, M2, M1, M0, EXPO)`.
- Named scalar constants: `1_2`, `1`, `2`, `1_3`, `1_ln2`, `1_ln10`, `m1`, `pi`, `ln2`, `ln10`, `sqrt2`.
- Function-specific auxiliary constants and tables:
  - `ln2_low` for `F7MOD_exp_`.
  - `1_sqrt3`, `pi_6` and numerator/denominator tables for `F7MOD_atan_`.
  - `pi_low` and polynomial coefficients for `F7MOD_sincos_`.
  - Coefficient sequences for `F7MOD_logx_`, `F7MOD_exp_`, `F7MOD_sinh_`, `F7MOD_asinacos_`.
- Flags field is also used to encode the special `_plusx` convention consumed by Horner evaluation.

## Control Flow
The file is purely declarative but heavily filtered. Top-level named constants are emitted either when the header is being declared (`IN_LIBF7_H`) or when the corresponding constant module is being built. When neither condition holds, the file switches into function-specific coefficient sections keyed by `F7MOD_*` plus secondary selection macros such as `ARRAY_NAME`, `FOR_NUMERATOR`, `FOR_DENOMINATOR`, `FOR_SIN`, and `FOR_COS`. The same file is therefore replayed in different macro environments to produce scalar objects, coefficient arrays, and count constants.

## Dependencies
- Consumed by `libf7-constdef.h`, `libf7-array.def`, and `libf7.h`.
- Depends on numerous selector macros defined by `libf7.c` before inclusion.
- Some comments reference MiniMax or approximation-quality choices, but the operational dependency is the macro environment rather than external tooling.

## Integration Points
- Provides the data behind constant-return modules like `const_pi` and table-driven routines such as `f7_logx`, `f7_exp`, `f7_sincos`, `f7_atan`, and `f7_asinacos`.
- The same database feeds both direct constant objects and flash/RAM-resident coefficient arrays depending on inclusion wrapper.
- Flags and omitted leading coefficients are designed to cooperate with `f7_horner`.

## Risks
- It is easy to treat this as “just data”, but inclusion context changes semantics substantially; the same entries can become declarations, objects, or table elements.
- Polynomial quality and domain assumptions are encoded only in comments and macro context, so accidental reuse under the wrong function guard would compile cleanly but compute nonsense.
- The mantissa bytes and exponent are hand-authored fixed-format values; off-by-one edits are hard to audit.

## Test/Build Signals
- The file’s many `F7MOD_*` guards are the clearest signal that constants are built piecemeal by function/module.
- Comments document intended approximation ranges and quality, which serve as the only local validation hints for table consumers.
- Reuse through both `libf7-constdef.h` and `libf7-array.def` confirms the design intent to keep one authoritative coefficient source.
