# Research: sources/gcc/gcc/config/netbsd-d.cc

## Purpose
This file provides NetBSD-specific target hooks for GCC’s D front end. It adds D version identifiers for the OS and registers `objectFormat` target info as `"elf"`.

## Important APIs/data structures
- `netbsd_d_os_builtins()`: adds `"Posix"` and `"NetBSD"` via `d_add_builtin_version`.
- `netbsd_d_handle_target_object_format()`: returns a GCC string literal tree containing `"elf"`.
- `netbsd_d_register_target_info()`: installs a `d_target_info_spec` table with the `objectFormat` handler.
- `gcc_targetdm targetdm = TARGETDM_INITIALIZER`: publishes the configured D target hook table.

## Control flow
During D front-end initialization, hook macros redirect `TARGET_D_OS_VERSIONS` and `TARGET_D_REGISTER_OS_TARGET_INFO` to the local functions. GCC then calls these hooks to populate built-in versions and trait handlers.

## Dependencies
- GCC target headers: `tm.h`, `tm_d.h`.
- D front-end infrastructure: `d/d-target.h`, `d/d-target-def.h`.
- Tree construction utility `build_string_literal`.

## Integration points
- Integrated through target hook macros rather than direct calls from other files.
- Affects D source features like `version (NetBSD)` and `__traits(getTargetInfo, "objectFormat")`.

## Risks
- The object format is hard-coded to ELF; if a NetBSD variant diverged, this file would need explicit adjustment.
- Small hook files like this are easy to overlook when updating per-language OS metadata across front ends.

## Test/build signals
- Builds only when the D front end is enabled.
- Useful tests are D compile tests checking `version (Posix)`, `version (NetBSD)`, and `__traits(getTargetInfo, "objectFormat") == "elf"`.

