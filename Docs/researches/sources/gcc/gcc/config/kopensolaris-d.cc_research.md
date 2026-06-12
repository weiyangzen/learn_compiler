# Research: sources/gcc/gcc/config/kopensolaris-d.cc

## Purpose
This file provides D front-end OS integration for GNU/kOpenSolaris targets. Like the kFreeBSD D support file, it mainly exposes version identifiers and object-format metadata.

## Important APIs/Data Structures
The file implements `kopensolaris_d_os_builtins`, `kopensolaris_d_handle_target_object_format`, and `kopensolaris_d_register_target_info`. Its local `handlers` table wires the D trait query `"objectFormat"` to an ELF string literal callback.

## Control Flow
During D target initialization, the registered hooks add `Posix`, `Solaris`, and `CRuntime_Glibc` builtin versions, then register target-info handlers. Later, D trait evaluation consults the handler table and returns `"elf"` for object format queries.

## Dependencies
It depends on common GCC headers and the D front-end target hook framework. The concrete helper calls mirror the kFreeBSD variant: `d_add_builtin_version`, `build_string_literal`, and `d_add_target_info_handlers`.

## Integration Points
The global `targetdm` export is the main integration point. This gives the D front end Solaris-flavored conditional compilation behavior on a GNU userland stack without affecting non-D front ends.

## Risks
Risk is modest and mostly semantic. Incorrect version strings would mislead D source that relies on `version(Solaris)` or runtime-family checks, and because the target is niche, those mismatches could escape notice for a long time.

## Test/Build Signals
Expected signals are D tests for `version(Posix)`, `version(Solaris)`, `version(CRuntime_Glibc)`, and `__traits(getTargetInfo, "objectFormat") == "elf"`. Compilation failures would usually indicate D hook API churn.
