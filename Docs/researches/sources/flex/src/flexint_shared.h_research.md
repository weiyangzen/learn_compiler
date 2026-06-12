# Research: sources/flex/src/flexint_shared.h

## Purpose
This header defines the portable integer typedefs used by flex and its generated skeletons. It is shared specifically so emitted scanners can use the same width-stable type names as the generator.

## Important APIs/data structures
- Typedefs: `flex_int8_t`, `flex_uint8_t`, `flex_int16_t`, `flex_uint16_t`, `flex_int32_t`, `flex_uint32_t`.
- Preprocessor branches for C++11 `<cstdint>`, C99 `<inttypes.h>`, MSVC `<stdint.h>`, or manual fallbacks.

## Control flow
- Compile-time detection picks the most standard integer-header path available.
- If standard headers are unavailable, it synthesizes the typedefs from primitive C types and `UINT_MAX`.

## Dependencies
- Depends on compiler feature macros such as `__cplusplus`, `__STDC_VERSION__`, and `_MSC_VER`.

## Integration points
- Included by `flexint.h`.
- Referenced in skeleton generation rules in `src/Makefile.am`, which makes it part of generated scanner compatibility.

## Risks
- Any mismatch between generator and emitted-skeleton assumptions about type widths would be serious.
- Manual fallbacks rely on typical C implementation properties, though they are conservative.

## Test/build signals
- The comment noting inclusion from skeletons highlights that this header serves both build-time and generated-code compatibility needs.
