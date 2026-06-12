# Research: sources/gcc/gcc/c/c-convert.cc

## Purpose
This file implements GNU C’s language-level `convert` routine. It takes an expression tree and a destination type and produces the GCC tree that represents the converted value, while also consulting target hooks and optionally adding sanitizer checks for some conversions.

## Important APIs/Data Structures
- Core worker:
  - `static tree c_convert (tree type, tree expr, bool init_const)`
- Public entry points:
  - `tree convert (tree type, tree expr)`
  - `tree convert_init (tree type, tree expr)`
- Important external helpers used by the implementation:
  - `targetm.invalid_conversion`
  - `targetm.convert_to_type`
  - `convert_to_integer`, `convert_to_pointer`, `convert_to_real`, `convert_to_fixed`, `convert_to_complex`, `convert_to_vector`
  - `c_objc_common_truthvalue_conversion`
  - `ubsan_instrument_float_cast`

## Control Flow
- `c_convert` first rejects error-marked inputs, target-prohibited conversions, and exact-type no-ops.
- It then gives the target a chance to override the conversion with `targetm.convert_to_type`.
- After stripping type no-ops, it handles special cases in a large `switch` on destination type code:
  - identical main variants fold directly
  - void conversions use `fold_convert_loc`
  - hardbool types become conditional expressions choosing target true/false values
  - integer/enum/bitint conversions may prepend UBSan float-cast instrumentation
  - boolean conversions go through common truthvalue conversion
  - pointer and `nullptr_t` conversions have dedicated null-pointer handling
  - real/fixed/complex/vector conversions dispatch to the appropriate converter
  - record/union conversions are allowed only for compatible types
- On success, most paths finish at `maybe_fold`, using `fold_init` for static initializers and `fold` otherwise.

## Dependencies
- `target.h` for target hooks
- `c-tree.h`, `convert.h`, and `langhooks.h`
- Sanitizer support from `ubsan.h`, plus `asan.h`/`attribs.h`
- GCC folding/tree utilities

## Integration Points
- This is the C front end’s implementation of the generic `convert` contract referenced in the file comments.
- Called broadly from expression semantics whenever C needs an implicit or explicit type conversion.
- Integrates with target customization and sanitizer instrumentation in one place, so both target behavior and safety instrumentation can affect conversion output.

## Risks
- Conversion semantics are central and highly coupled to tree-code conventions; mistakes can cascade throughout the front end.
- The file depends on many invariants about which conversions may be represented as `NOP_EXPR`, as documented in its opening comments.
- `nullptr_t`, hardbool, vector lax-conversion, and float-cast UBSan cases all add specialized branches that can regress independently.

## Test/Build Signals
- Build signal is successful compilation and linkage with target hooks and conversion helpers.
- Strong functional signals include front-end tests for casts, implicit conversions, `nullptr_t`, vector conversions, hardbool behavior, static initializers, and `-fsanitize=float-cast-overflow`.
