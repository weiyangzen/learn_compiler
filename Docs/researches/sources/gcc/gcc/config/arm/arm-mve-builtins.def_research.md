# Research: sources/gcc/gcc/config/arm/arm-mve-builtins.def

## Purpose
This file is the X-macro inventory for Arm MVE builtin metadata. It centralizes the non-code facts that the MVE implementation reuses multiple times: mode suffixes, ACLE vector/predicate types, type suffixes, and then the full builtin-group catalog via the included `arm-mve-builtins-base.def`.

## Important APIs/Data Structures
- Macro contracts defined or defaulted here:
  - `DEF_MVE_MODE`
  - `DEF_MVE_TYPE`
  - `DEF_MVE_TYPE_SUFFIX`
  - `DEF_MVE_FUNCTION`
- Mode entries:
  - `n`, `offset`, `r`, `wb`
- Type entries:
  - predicate `mve_pred16_t`
  - integer vectors `uint8x16_t` through `int64x2_t`
  - floating vectors `float16x8_t`, `float32x4_t`
- Type suffix entries:
  - integer suffixes `s8/s16/s32/s64`, `u8/u16/u32/u64`
  - polynomial suffixes `p8/p16`
  - floating suffixes `f16/f32`
- `REQUIRES_FLOAT` is rebound around type and suffix blocks so consumers can derive ABI/extension requirements from the same source list.

## Control Flow
- The file has no runtime control flow.
- Its operational model is repeated inclusion with different macro definitions:
  - one inclusion produces enums
  - another produces static descriptor tables
  - another can produce registration logic or declarations
- After the local type/mode blocks, it includes `arm-mve-builtins-base.def`, which contributes the function-group inventory through the same macro protocol.

## Dependencies
- Requires consumers to define some or all of the `DEF_MVE_*` macros before inclusion.
- Falls back to empty macro definitions so partial consumers can reuse only the sections they need.
- Depends on GCC tree/type symbols in the type blocks, such as `boolean_type_node`, `arm_fp16_type_node`, and `get_typenode_from_name(...)`.

## Integration Points
- `arm-mve-builtins.h` uses it to build enums like `vector_type_index`, `mode_suffix_index`, and `type_suffix_index`.
- `arm-mve-builtins.cc` uses it to build the concrete descriptor arrays `vector_types`, `mode_suffixes`, and `type_suffixes`.
- Through `#include "arm-mve-builtins-base.def"`, it feeds the function-group registration path that later produces all builtin decls and overload entries.

## Risks
- This file is schema, not just data. Changing entry order or macro argument meaning can silently break every consumer that assumes index stability.
- Numeric or naming drift in the type-suffix inventory would affect overload resolution, vector-type lookup, diagnostics, and code generation.
- `REQUIRES_FLOAT` is contextual state carried by the preprocessor. Misplacing the `#define` or `#undef` blocks would incorrectly classify types and suffixes.
- Because consumers rely on sentinel conventions and enum ordering, “simple” edits can create mismatches that only surface deep in registration or lowering.

## Test/Build Signals
- The default empty macro definitions make the file resilient to selective inclusion and are a build-time signal that it is meant for multi-pass consumption.
- Successful compilation of `arm-mve-builtins.h` and `arm-mve-builtins.cc` is an immediate validation that the macro inventory still matches consumer expectations.
- The include of `arm-mve-builtins-base.def` is a strong integration signal: this file is the root metadata hub rather than a narrow type-only list.
