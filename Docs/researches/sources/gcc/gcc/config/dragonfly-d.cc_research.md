# Research: sources/gcc/gcc/config/dragonfly-d.cc

## Purpose
Implements DragonFly BSD specific D front-end hooks. It registers DragonFly/Posix version identifiers and reports ELF as the target object format.

## Important APIs/Data Structures
- `dragonfly_d_os_builtins()`: adds `DragonFlyBSD` and `Posix` version tags.
- `dragonfly_d_handle_target_object_format()`: returns `"elf"` as a tree string literal.
- `dragonfly_d_register_target_info()`: installs the `"objectFormat"` handler with a `d_target_info_spec` table.
- `TARGET_D_OS_VERSIONS` and `TARGET_D_REGISTER_OS_TARGET_INFO` override the default D hooks.
- `struct gcc_targetdm targetdm = TARGETDM_INITIALIZER;`.

## Control Flow
- Initialization-time hook registration is straight-line and static.
- Queries for target info hit the installed handler and always receive the constant `"elf"` result.
- Version builtin setup always adds the same two identifiers.

## Dependencies
- D front-end target infrastructure from `tm_d.h`, `d/d-target.h`, and `d/d-target-def.h`.
- GCC tree string creation helpers.

## Integration Points
- Consumed by D conditional compilation and `__traits(getTargetInfo, "objectFormat")` on DragonFly targets.
- Provides the DragonFly analogue of `darwin-d.cc`, but with BSD/ELF semantics rather than Apple/Mach-O ones.

## Risks
- Hard-coded OS identity is intentionally narrow; any future DragonFly-specific distinctions would need to be added explicitly.
- Assumes ELF remains the only relevant object format for GCC DragonFly targets.

## Test/Build Signals
- No embedded tests.
- Expected signal is correct D target metadata on DragonFly builds, especially version conditions and object-format introspection.
