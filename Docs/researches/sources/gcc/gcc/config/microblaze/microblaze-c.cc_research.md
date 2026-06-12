# Research: sources/gcc/gcc/config/microblaze/microblaze-c.cc

## Purpose
This file provides the MicroBlaze-specific C-family preprocessor builtin definitions. Its role is to expose CPU identity, endianness, and optional hardware-feature macros to source code based on the active target flags.

## Important APIs/Data Structures
The only exported API is:
- `microblaze_cpp_define (cpp_reader *pfile)`

It uses local convenience macros:
- `builtin_define(TXT)` mapped to `cpp_define`
- `builtin_assert(TXT)` mapped to `cpp_assert`

Feature probes are driven by target flags such as:
- `TARGET_LITTLE_ENDIAN`
- `TARGET_SOFT_MUL`
- `TARGET_MULTIPLY_HIGH`
- `TARGET_SOFT_DIV`
- `TARGET_BARREL_SHIFT`
- `TARGET_PATTERN_COMPARE`
- `TARGET_HARD_FLOAT`
- `TARGET_FLOAT_CONVERT`
- `TARGET_FLOAT_SQRT`

## Control Flow
`microblaze_cpp_define` runs linearly:
1. emit core CPU assertions and identity macros
2. emit endian-specific macros
3. for each optional hardware feature, conditionally emit both deprecated non-`__` names when `!flag_iso` and the canonical double-underscore form

There is no deeper branching beyond target-flag checks.

## Dependencies
The file depends on:
- GCC preprocessor interfaces from `c-family/c-common.h`
- target flag state from `target.h`
- `flag_iso` from front-end option handling

Within this subset, its declarations are exposed by `microblaze-protos.h`, and its behavior complements the Linux-level builtin hook in `linux.h`.

## Integration Points
- C and C++ preprocessing for MicroBlaze compilation
- source-level feature tests in runtime libraries, headers, or user code
- target option handling from the wider MicroBlaze backend, since the macros reflect backend feature flags

## Risks
- The file intentionally emits both legacy and modern macro names for some features; removing either side could break existing code.
- Feature macros are direct reflections of target flags, so stale or inconsistent option initialization elsewhere in the backend would leak into user-visible preprocessor state.
- `flag_iso` suppresses legacy names only, creating dual behavior that tests must account for.

## Test/Build Signals
- Preprocessed output should include `__MICROBLAZE__`, `__microblaze__`, and one of `__MICROBLAZEEL__` or `__MICROBLAZEEB__`.
- Hardware-feature options should toggle the corresponding `__HAVE_HW_*__` macros.
- In non-ISO modes, legacy macros like `HAVE_HW_MUL` should also appear.
