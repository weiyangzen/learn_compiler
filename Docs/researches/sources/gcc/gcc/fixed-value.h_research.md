# Research: sources/gcc/gcc/fixed-value.h

## Purpose
This header defines GCC's fixed-point constant value interface. It exposes the storage type, well-known fixed constants, construction helpers, conversion routines, arithmetic, comparison, hashing, formatting, and tree/RTL integration declarations used by GCC components that manipulate fixed-point constants.

## Important APIs/Data Structures
- `struct fixed_value` stores fixed-point data in `double_int data` and records the associated `scalar_mode_pod mode`.
- `FIXED_VALUE_TYPE` is the public macro alias used throughout GCC fixed-point code.
- `fconst0` and `fconst1` are global fixed-point zero and one constant tables, indexed by `FCONST0(mode)` and `FCONST1(mode)`.
- `CONST_FIXED_FROM_FIXED_VALUE` and `const_fixed_from_double_int` wrap fixed values into RTL `CONST_FIXED` nodes.
- Public conversion routines include `fixed_from_double_int`, `fixed_from_string`, `fixed_convert`, `fixed_convert_from_int`, `fixed_convert_from_real`, and `real_convert_from_fixed`.
- Tree integration is exposed through `build_fixed`.
- Utility APIs include `fixed_identical`, `fixed_hash`, `fixed_to_decimal`, `fixed_arithmetic`, `fixed_compare`, and `fixed_isneg`.

## Control Flow
The header itself has no runtime control flow beyond the inline `const_fixed_from_double_int`. That inline function constructs a `FIXED_VALUE_TYPE` from a raw payload and mode, then immediately delegates to `const_fixed_from_fixed_value` to produce an RTL node. The rest of the file establishes declarations and access macros used by implementation files and callers.

## Dependencies
- Requires GCC core types for `double_int`, `scalar_mode`, `scalar_mode_pod`, `machine_mode`, `rtx`, `tree`, and `REAL_VALUE_TYPE`.
- Depends on machine-mode ordering for `FCONST0(mode)` and `FCONST1(mode)`, specifically offsets from `QQmode` and `HAmode`.
- Uses GCC garbage-collection annotation `GTY(())` on `struct fixed_value`.

## Integration Points
- Implemented primarily by `fixed-value.cc`, with `build_fixed` supplied by `tree.cc`.
- Used by front ends and constant folders that need to parse fixed-point literals, fold fixed arithmetic, compare constants, or create fixed-point tree and RTL constants.
- The inline RTL constructor connects raw target-mode payloads to `const_fixed_from_fixed_value`, allowing machine descriptions and RTL code to build constants without duplicating extension rules.

## Risks
- The constant table index macros assume a stable contiguous ordering of fixed-point machine modes; mode reordering would break indexing.
- `MAX_FCONST0` and `MAX_FCONST1` encode the expected number of fixed zero/one constants and must track the supported fixed-point mode set.
- Because `fixed_value` stores raw bits plus mode, callers must not compare or reinterpret `data` without respecting mode signedness and precision.
- The inline constructor inherits all extension behavior from `fixed_from_double_int`; callers passing payloads wider than the target mode must expect sign or zero extension.

## Test/Build Signals
- Header build coverage comes from any GCC component including fixed-point support; missing type declarations or mode enum changes surface as compile errors.
- Functional signals are indirect: tests for fixed literals, fixed arithmetic folding, tree fixed constants, and RTL `CONST_FIXED` construction validate this interface.
- Constant table indexing should be covered by tests that use all fract, unsigned fract, accum, and unsigned accum modes.
