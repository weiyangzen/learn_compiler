# Research: sources/gcc/gcc/config/linux.cc

## Purpose
This file implements Linux runtime-policy hooks used by GCC backends. It answers which libc functions are assumed available, how much libm error budget is allowed, and which default `_FORTIFY_SOURCE` level should be used.

## Important APIs/Data Structures
The main functions are `linux_libc_has_function`, `linux_libm_function_max_error`, and `linux_fortify_source_default_level`. They branch on global option macros such as `OPTION_GLIBC`, `OPTION_MUSL`, `OPTION_BIONIC`, and on glibc version macros like `TARGET_GLIBC_MAJOR` and `TARGET_GLIBC_MINOR`.

## Control Flow
`linux_libc_has_function` first grants universal support for glibc and musl, then handles Bionic as a restricted subset for selected function classes. `linux_libm_function_max_error` dispatches to a glibc-specific error model when glibc is selected and otherwise falls back to the default model. `linux_fortify_source_default_level` raises the default fortify level to `3` only for glibc 2.35+ and otherwise returns `2`.

## Dependencies
The file depends on Linux target option macros from `linux.h`, declarations from `linux-protos.h`, generic target hooks from `target.h`/`targhooks.h`, and helper functions such as `glibc_linux_libm_function_max_error` and `default_libm_function_max_error`.

## Integration Points
It is the code behind hook bindings installed by `linux.h`, so generic optimization and fortify logic in GCC can query libc capabilities through target hooks rather than hardcoding Linux-specific assumptions.

## Risks
These functions encode policy rather than syntax, so regressions are semantic: enabling unavailable libc functions can cause wrong optimizations or missed fallback paths, and a wrong fortify default changes user-visible diagnostics and code generation. The Bionic subset is particularly fragile because it is hand-curated.

## Test/Build Signals
Signals come from Linux-target tests that probe builtin availability assumptions, libm accuracy metadata, and the default fortify level under different glibc versions. Backend compilation is usually straightforward; the real failures are behavioral regressions in optimization or headers-driven fortified builds.
