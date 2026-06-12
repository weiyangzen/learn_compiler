# Research: sources/gcc/gcc/config/riscv/freebsd.h

## Purpose
Overrides generic RISC-V target specs for FreeBSD ELF systems, primarily around linking, startup search paths, and a few ABI-visible type defaults.

## Important APIs/data structures
- `WCHAR_TYPE` and `WCHAR_TYPE_SIZE` overrides.
- `SUBTARGET_EXTRA_SPECS`, `CC1_SPEC`, and a FreeBSD-specific `LINK_SPEC`.
- `STARTFILE_PREFIX_SPEC` for ABI- and XLEN-qualified library directories.

## Control flow
This is driver-configuration data. GCC expands these spec strings during compilation and link command construction, selecting the right dynamic linker, startfile search directories, and FreeBSD linker flags.

## Dependencies
Depends on FreeBSD-specific macros like `FBSD_DYNAMIC_LINKER` and `FBSD_LINK_PG_NOTE`, plus generic RISC-V spec fragments such as `XLEN_SPEC`, `ABI_SPEC`, and `DEFAULT_ENDIAN_SPEC`.

## Integration points
Used only by FreeBSD target builds, layering OS policy on top of the generic RISC-V backend.

## Risks
Driver specs are fragile and platform-specific. A wrong path fragment or mode combination can break linking without affecting normal compilation, making regressions easy to miss outside FreeBSD CI.

## Test/build signals
Validation comes from successful FreeBSD-targeted compile/link tests and correct runtime loader selection. The header itself contains no executable checks.
