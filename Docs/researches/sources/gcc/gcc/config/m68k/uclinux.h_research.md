# Research: sources/gcc/gcc/config/m68k/uclinux.h

## Purpose
This header adapts the m68k/ColdFire GNU target for uClinux with ELF objects that are post-processed into FLAT binaries. It primarily rewrites driver specs, libc selection, and preprocessor builtins so GCC emits the right startup files, linker options, and ABI-visible macros for this deployment model.

## Important APIs/Data Structures
The substantive interfaces are driver/spec macros:
- `STARTFILE_SPEC` chooses `crt1.o` or `Scrt1.o`, then `crti.o` and `crtbegin.o`.
- `ENDFILE_SPEC` emits `crtend.o` and `crtn.o`.
- `LIB_SPEC` injects `-R libc.gdb` for shared-library mode, `-lpthread` for pthread builds, and `-lc`.
- `LINK_SPEC` defaults to `-elf2flt` and passes shared-library IDs when `mid-shared-library` is enabled.
- `TARGET_OS_CPP_BUILTINS()` augments generic GNU user builtins with `__uClinux__` and, when `TARGET_ID_SHARED_LIBRARY` is set, defines `__ID_SHARED_LIBRARY__`, `__GXX_MERGED_TYPEINFO_NAMES=0`, and `__GXX_TYPEINFO_EQUALITY_INLINE=0`.
- `DRIVER_SELF_SPECS` makes `-msep-data` the default PIC mode outside `mid-shared-library`.
- `M68K_OFFSETS_MUST_BE_WITHIN_SECTIONS_P` is forced to `1`.

There are no local structs or functions.

## Control Flow
This file’s behavior is compile-driver and preprocessing driven:
1. GCC driver expands the overridden `*_SPEC` macros while constructing assembler and linker command lines.
2. `TARGET_OS_CPP_BUILTINS()` executes during preprocessor setup and conditionally emits extra macros for ID-based shared libraries.
3. `DRIVER_SELF_SPECS` rewrites user options before later compilation stages.

## Dependencies
Visible dependencies in the file are:
- `GNU_USER_TARGET_OS_CPP_BUILTINS()`
- `TARGET_ID_SHARED_LIBRARY`
- `FPIE_OR_FPIC_SPEC`
- GCC driver spec expansion machinery

The comments also imply reliance on external tools like `elf2flt` and on uClinux FLAT loader behavior.

## Integration Points
This header integrates with:
- GCC driver startup/endfile selection
- C/C++ preprocessing environment
- the linker invocation path for ELF-to-FLAT conversion
- C++ RTTI/typeinfo behavior for shared-library builds through the `__GXX_*` macros
- relocation validation via `M68K_OFFSETS_MUST_BE_WITHIN_SECTIONS_P`

## Risks
- The default `-elf2flt` behavior assumes the post-link conversion tool is always available.
- The special handling for ID shared libraries changes RTTI/typeinfo semantics; mismatches with runtime libraries would be subtle.
- The forced within-section relocation rule is conservative and can reject otherwise workable layouts if surrounding code evolves.
- Driver-spec logic is stringly typed, so option-name drift elsewhere in the port would break behavior without local diagnostics.

## Test/Build Signals
Expected signals include:
- Link lines should include `-elf2flt` unless the user already passed an `elf2flt` option.
- PIC/PIE builds should acquire `-msep-data` unless `mid-shared-library` is active.
- Preprocessed output should contain `__uClinux__`, and shared-library-ID builds should contain the extra `__ID_SHARED_LIBRARY__` and `__GXX_*` macros.
- Successful links should reference the expected CRT objects and libc selection from the rewritten specs.
