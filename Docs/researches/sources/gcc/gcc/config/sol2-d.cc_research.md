# Research: sources/gcc/gcc/config/sol2-d.cc

## Purpose
This file provides Solaris target hooks for the GCC D front end, exposing Solaris OS-version builtins and target-info metadata.

## Important APIs/Data Structures
- Hook functions `solaris_d_os_builtins`, `solaris_d_handle_target_object_format`, and `solaris_d_register_target_info`.
- D front-end registration structure `d_target_info_spec`.
- Target hook binding through `TARGET_D_OS_VERSIONS`, `TARGET_D_REGISTER_OS_TARGET_INFO`, and `targetdm`.

## Control Flow
When the D front end initializes target metadata, `solaris_d_os_builtins` adds the `Posix` and `Solaris` version identifiers. Separately, `solaris_d_register_target_info` registers a handler for `__traits(getTargetInfo, "objectFormat")`, which returns the literal string `"elf"`.

## Dependencies
The file depends on D target APIs from `d/d-target.h` and `d/d-target-def.h`, plus general target header state from `tm.h`. It assumes Solaris uses ELF object format.

## Integration Points
This is the Solaris-specific D-language glue layer, parallel to the C++, Rust, and generic Solaris support files. It contributes only front-end metadata, not assembler or linker behavior.

## Risks
The implementation is small, but any mismatch between reported target info and actual Solaris D runtime expectations would be user-visible. The hard-coded object format is also a policy assumption rather than derived state.

## Test/Build Signals
Validation comes from D front-end tests for version identifiers and `getTargetInfo("objectFormat")` on Solaris targets. Build success requires the D target hook tables to accept these hook assignments.
