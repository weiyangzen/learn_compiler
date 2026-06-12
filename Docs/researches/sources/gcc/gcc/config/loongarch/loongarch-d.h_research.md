# Research: sources/gcc/gcc/config/loongarch/loongarch-d.h

## Purpose
This header connects LoongArch-specific D frontend helpers to GCC’s D target hook macros. It is the declaration and wiring layer for the implementation in `loongarch-d.cc`.

## Important APIs/data structures
- Declarations for `loongarch_d_target_versions()` and `loongarch_d_register_target_info()`.
- Macro mappings:
  - `TARGET_D_CPU_VERSIONS`
  - `TARGET_D_REGISTER_CPU_TARGET_INFO`

## Control flow
The header has no runtime control flow. Its effect is compile-time hook substitution: when the D frontend includes this header in the target configuration path, GCC resolves the D hook macros to the LoongArch implementations.

## Dependencies
- The declared functions are defined in `loongarch-d.cc`.
- Consumers are the D frontend target hook assembly path.

## Integration points
- Provides the compile-time binding between generic D frontend hooks and LoongArch-specific implementations.
- Keeps hook selection centralized, so changing the implementation names only requires editing this header and the corresponding `.cc` file.

## Risks
- Hook macros silently determine which target behavior the D frontend sees. If this header is not included in the right configuration path, LoongArch-specific D behavior disappears without changes to the implementation file itself.
- Signature drift between declarations and implementation would only surface at build time.

## Test/build signals
- Successful builds confirm the hook names and signatures still match GCC’s D frontend expectations.
- Frontend behavior tests for LoongArch D target versions indirectly verify that this header is included and wired correctly.
