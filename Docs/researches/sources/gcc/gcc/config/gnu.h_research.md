# Research: sources/gcc/gcc/config/gnu.h

## Purpose
This header layers GNU/Hurd-specific configuration on top of the more general GNU userspace setup, defining GNU/Mach preprocessor builtins and overriding startup-file specs for the GNU system.

## Important APIs/Data Structures
- `OPTION_GLIBC_P(opts)` and `OPTION_GLIBC`: declare that GNU/Hurd uses the glibc libc selection in this configuration.
- `GNU_USER_TARGET_OS_CPP_BUILTINS()`: defines `__gnu_hurd__`, `__GNU__`, standard `unix`, `__MACH__`, and corresponding system assertions.
- Overrides `STARTFILE_SPEC`, with separate forms depending on `HAVE_LD_PIE`.

## Control Flow
This is compile-time/spec-time configuration:
- The preprocessor builtin macro is expanded during target builtin initialization, publishing GNU/Mach/Hurd identity to user code.
- `STARTFILE_SPEC` selection is resolved by the GCC driver during linking, varying on `shared`, profiling flags, `static`, `static-pie`, and PIE support.
- A preprocessor warning is emitted if `gnu.h` is included before `gnu-user.h`, because the file expects to override an existing GNU userspace startfile policy.

## Dependencies
- Expects `DEFAULT_LIBC`, `LIBC_GLIBC`, and possibly `HAVE_LD_PIE` to be defined by the including target configuration.
- Assumes inclusion after `gnu-user.h` so its `STARTFILE_SPEC` override is meaningful.

## Integration Points
- Used by GNU/Hurd target configurations to add Hurd-specific builtins while preserving the broader glibc userspace setup from `gnu-user.h`.
- The overridden `STARTFILE_SPEC` controls use of `crt0.o`/`crt1.o` variants specific to the GNU system.

## Risks
- Include-order dependence is explicit; including it before `gnu-user.h` risks incomplete overrides.
- Startup-file spec differences from Linux/glibc targets are subtle and can affect every executable link on GNU/Hurd.
- Hardcoded system assertions assume Mach-based GNU semantics and should not leak into non-Hurd targets.

## Test/Build Signals
- Preprocessor tests can validate `__gnu_hurd__`, `__GNU__`, and `__MACH__`.
- Link tests across PIE/static/profile combinations are the main runtime signal that the custom `STARTFILE_SPEC` remains correct.
