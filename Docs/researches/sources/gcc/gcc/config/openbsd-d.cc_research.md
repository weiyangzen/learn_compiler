# Research: sources/gcc/gcc/config/openbsd-d.cc

## Purpose
This file provides OpenBSD-specific target hooks for GCC's D front end. It exposes OS version tags and target-info handlers so D code can query the operating system and object format.

## Important APIs/data structures
- `openbsd_d_os_builtins()` adds D builtin versions `Posix` and `OpenBSD` via `d_add_builtin_version`.
- `openbsd_d_handle_target_object_format()` returns a string literal tree containing `"elf"` for `__traits(getTargetInfo, "objectFormat")`.
- `openbsd_d_register_target_info()` registers the object-format handler through a small `d_target_info_spec` table and `d_add_target_info_handlers`.
- `targetdm` is instantiated as `TARGETDM_INITIALIZER` after overriding `TARGET_D_OS_VERSIONS` and `TARGET_D_REGISTER_OS_TARGET_INFO`.

## Control flow
When the D front end initializes its target hooks for an OpenBSD target, GCC uses the macro overrides near the bottom of the file. That causes one hook to register builtin version identifiers and another to register target-info handlers. Later, when D code requests `"objectFormat"`, GCC invokes `openbsd_d_handle_target_object_format()` and returns an ELF string literal.

## Dependencies
- GCC configuration and target headers: `config.h`, `system.h`, `coretypes.h`, `tm.h`, `tm_d.h`.
- D front-end target interfaces: `d/d-target.h` and `d/d-target-def.h`.

## Integration points
- Integrates directly with GCC D front-end target machinery through `TARGET_D_OS_VERSIONS`, `TARGET_D_REGISTER_OS_TARGET_INFO`, and `struct gcc_targetdm`.
- Depends on the generic OpenBSD target family only conceptually; this file itself exposes D-language metadata rather than general compiler specs.

## Risks
- The object format is hard-coded to `"elf"`. If a non-ELF OpenBSD variant were ever introduced, this hook would need updating.
- The file only advertises two version identifiers, so any D code relying on more granular OpenBSD version feature flags would need separate support elsewhere.

## Test/build signals
- Successful build requires the D front-end target interfaces to remain stable.
- Behavioral signals would come from D tests that check `version (Posix)`, `version (OpenBSD)`, and `__traits(getTargetInfo, "objectFormat")`.
