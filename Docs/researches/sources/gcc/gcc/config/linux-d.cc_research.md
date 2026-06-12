# Research: sources/gcc/gcc/config/linux-d.cc

## Purpose
This file provides Linux-family D front-end target metadata, including Android and libc-flavor distinctions. It is the D analogue of the generic Linux C/C++ target personality layer.

## Important APIs/Data Structures
The main functions are `linux_d_os_builtins`, `linux_d_handle_target_object_format`, and `linux_d_register_target_info`. The handler table for `d_target_info_spec` maps `"objectFormat"` to an ELF-returning callback, while the builtin-version logic branches on `TARGET_ANDROID`, `OPTION_GLIBC`, `OPTION_UCLIBC`, `OPTION_BIONIC`, and `OPTION_MUSL`.

## Control Flow
Initialization first adds the generic `Posix` and `linux` versions, optionally adds `Android`, then selects exactly one runtime-family version string based on the chosen libc. Trait queries later flow through the registered handler and return `"elf"` for object format.

## Dependencies
The file depends on target option macros from the Linux config layer and on D front-end hook infrastructure. It uses helpers from `d/d-target.h` and standard GCC tree construction via `build_string_literal`.

## Integration Points
Its integration point is the `targetdm` hook table for the D front end. Through that hook table, Linux libc selection and Android mode become visible to D conditional compilation without duplicating logic in D-specific option parsing.

## Risks
The main risk is keeping D’s view of libc and OS identity synchronized with the non-D target configuration. If a new libc option or Android behavior changes elsewhere and this file is not updated, D code may take the wrong compile-time branches.

## Test/Build Signals
Signals include D tests for `version(linux)`, `version(Android)` when enabled, and the correct `CRuntime_*` builtin version for glibc, uClibc, Bionic, or musl. Compile-time target-info tests should also confirm `"elf"` object format.
