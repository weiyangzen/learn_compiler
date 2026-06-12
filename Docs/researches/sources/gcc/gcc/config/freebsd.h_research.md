# Research: sources/gcc/gcc/config/freebsd.h

## Purpose
Applies the common FreeBSD target configuration at the GCC backend level: OS builtins, driver specs, sanitizer/SSP link adjustments, ELF object-format selection, and a few ABI defaults.

## Important APIs/Data Structures
- Rebinds `TARGET_OS_CPP_BUILTINS`, `CPP_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `LIB_SPEC` to FreeBSD-specific definitions.
- Defines `LINK_EH_SPEC`, optional `LINK_SSP_SPEC`, and sanitizer early-link specs when linker support exists.
- Sets `TARGET_LIBC_HAS_FUNCTION` to `bsd_libc_has_function`.
- Declares `OBJECT_FORMAT_ELF`, `WCHAR_TYPE`, `WINT_TYPE`, `MATH_LIBRARY_PROFILE`, and `TARGET_POSIX_IO`.

## Control Flow
Like other config headers, this is macro configuration:
1. Driver preprocessing/link stages consume the FreeBSD specs.
2. Runtime library selection uses SSP/sanitizer/linker feature fragments.
3. Backend/runtime code sees object-format and libc-capability macros.

## Dependencies
- Depends on `freebsd-spec.h` providing `FBSD_*` building blocks.
- Uses feature guards such as `HAVE_LD_EH_FRAME_HDR`, `TARGET_LIBC_PROVIDES_SSP`, `HAVE_LD_AS_NEEDED`, and `HAVE_LD_STATIC_DYNAMIC`.

## Integration Points
- Included by architecture-specific FreeBSD target headers as the OS layer.
- Influences both driver behavior and some backend/runtime assumptions.

## Risks
- Link spec changes affect every FreeBSD architecture using this base file.
- Sanitizer and SSP flags are sensitive to linker behavior and library availability.
- ABI-facing type definitions must match system expectations.

## Test/Build Signals
- Strong validation comes from FreeBSD-target bootstrap/link tests, especially sanitizer builds, `-fstack-protector*`, `-pthread`, `-static-libasan`, and `-static-pie` combinations.
