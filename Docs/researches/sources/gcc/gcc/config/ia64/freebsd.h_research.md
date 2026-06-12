# Research: sources/gcc/gcc/config/ia64/freebsd.h

## Purpose
This header adapts the IA-64 target to FreeBSD ELF conventions, primarily in linker specification and ABI type-size details.

## Important APIs/Data Structures
- `SUBTARGET_EXTRA_SPECS` injects the FreeBSD dynamic-linker spec.
- `LINK_SPEC` encodes shared/static/dynamic-linker handling for FreeBSD.
- ABI-related overrides include `WCHAR_TYPE_SIZE 32`, `TARGET_ELF 1`, and `JMP_BUF_SIZE 76`.

## Control Flow
The file is entirely declarative. GCC's driver parses the `LINK_SPEC` string at invocation time, while the remaining macros influence ABI-facing type and runtime assumptions during compilation.

## Dependencies
It depends on FreeBSD support macros such as `FBSD_DYNAMIC_LINKER` and on generic IA-64 and ELF target infrastructure. The comments make clear that some defaults from earlier headers are intentionally overridden.

## Integration Points
This header feeds both the driver and the C-family ABI layer for IA-64 FreeBSD. Dynamic linking, symbol export behavior, `wchar_t` sizing, and `setjmp`-related layout assumptions all inherit from it.

## Risks
Driver spec mistakes are the main risk, especially in shared versus static linking behavior. ABI overrides such as `WCHAR_TYPE_SIZE` and `JMP_BUF_SIZE` are also sensitive because they must agree with the operating system's headers and runtime.

## Test/Build Signals
Expected signals are successful FreeBSD IA-64 links with the right dynamic linker, correct `wchar_t` sizing in compiled code, and compatibility with system `jmp_buf` layout expectations. The file itself contains no local tests.
