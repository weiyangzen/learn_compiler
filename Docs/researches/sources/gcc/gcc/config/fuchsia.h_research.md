# Research: sources/gcc/gcc/config/fuchsia.h

## Purpose
This header defines the common GCC target policy for Fuchsia across architectures: startup files, default PIE behavior, default libraries, linker hardening flags, musl-related option identity, and predefined preprocessor macros.

## Important APIs/data structures
- Runtime object specs: `STARTFILE_SPEC`, `ENDFILE_SPEC`.
- Compiler defaults: `CC1_SPEC` injects `-fPIE` when no PIC/PIE mode is explicitly chosen.
- Link/library specs: `LIB_SPEC`, `LINK_SPEC`.
- libc identity hooks: `OPTION_MUSL`, `OPTION_MUSL_P`.
- Preprocessor hooks: `TARGET_SUB_OS_CPP_BUILTINS`, `TARGET_OS_CPP_BUILTINS`.

## Control flow
- Driver expansion uses `CC1_SPEC` first to default code generation to PIE unless disabled by explicit `fno-*` or `fpic`/`fpie` flags.
- Link invocation then applies Fuchsia-specific hardening and ELF flags such as `-z relro`, `-z now`, `-z text`, GNU hash style, build IDs, and `ld.so.1` as the default dynamic linker for dynamic non-shared links.
- Library selection wraps core libraries inside `--start-group/--end-group` and conditionally includes `-lgcc_s` for non-static links.
- Front ends call `TARGET_OS_CPP_BUILTINS`, which always defines `__fuchsia__` and then delegates to any subtarget-specific builtin hook.

## Dependencies
- Assumes an ELF toolchain and Fuchsia userland libraries `mxio`, `magenta`, `c`, and `launchpad`.
- Depends on GCC driver-spec machinery and optional `TARGET_SUB_OS_CPP_BUILTINS` overrides from architecture-specific target files.
- Hardcodes musl identity even though the visible library list is Fuchsia-specific rather than generic musl-only naming.

## Integration points
- Used as a shared base header for multiple Fuchsia target triples.
- Interacts with architecture-specific target headers that define `TARGET_SUB_OS_CPP_BUILTINS`.
- Affects both compiler defaults and linker command lines globally for Fuchsia targets.

## Risks
- Defaulting to PIE is a policy decision with broad codegen impact; changing it affects ABI, relocation behavior, and test baselines.
- The library list is historical and platform-specific; removing or renaming any library would immediately break link behavior.
- `OPTION_MUSL_P(opts)` unconditionally returns true, so generic GCC logic will always treat these targets as musl-like.

## Test/build signals
- Driver tests should verify implicit `-fPIE`, library grouping, and linker hardening flags.
- Preprocessor tests should confirm `__fuchsia__`.
- Link tests for static, shared, and dynamically linked binaries are the strongest validation of this file.
