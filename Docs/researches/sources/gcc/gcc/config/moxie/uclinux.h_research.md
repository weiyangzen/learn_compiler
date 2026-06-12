# Research: sources/gcc/gcc/config/moxie/uclinux.h

## Purpose
Adapts the Moxie target for uClinux by selecting flat-binary startup/link behavior, GNU userland builtins, and a reduced libc capability model.

## Important APIs/data structures
- `STARTFILE_SPEC` chooses `crt1`, `crti`, and `crtbegin` for non-shared links.
- `LINK_SPEC` forces `-elf2flt`, matching flat-binary toolchains.
- `TARGET_OS_CPP_BUILTINS()` delegates to `GNU_USER_TARGET_OS_CPP_BUILTINS()`.
- `TARGET_LIBC_HAS_FUNCTION` is overridden to `no_c99_libc_has_function`.

## Control flow
- Driver startup flow changes first: non-shared links pull in `crt1` instead of the generic Moxie `crt0`.
- Linker invocation always adds `-elf2flt`, routing output through the flat-binary conversion path expected by uClinux.
- Preprocessing inherits GNU userland OS builtins rather than Moxie-specific custom ones.
- Libc capability queries inside GCC use the conservative `no_c99_libc_has_function` hook, affecting builtin/libcall decisions.

## Dependencies
- Depends on GNU user configuration support for `GNU_USER_TARGET_OS_CPP_BUILTINS()`.
- Requires `elf2flt`-style linker support and the named startup objects to exist in the target sysroot.
- Overlays the generic Moxie target rather than standing alone.

## Integration points
- Used by the Moxie uClinux target tuple to keep compiler and linker behavior aligned with a flat-binary runtime.
- Influences both driver specs and libc feature probing.

## Risks
- Forcing `-elf2flt` is environment-specific; builds will fail if the external linker/binutils setup does not match.
- The simplified libc feature hook may disable optimizations or builtins even when a newer libc actually supports them.

## Test/build signals
- Link tests should confirm `-elf2flt` is present and startup files switch between shared and non-shared cases correctly.
- Preprocessor tests should confirm GNU user OS builtins rather than Moxiebox/RTEMS ones.
- Runtime/library conformance tests should expect conservative C99 libc feature assumptions.
