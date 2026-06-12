# Research: sources/gcc/gcc/config/aarch64/aarch64-elf-raw.h

## Purpose
This header defines bare-metal ELF driver specs for AArch64. It specializes startup files, link command fragments, and `cc1`/`cc1plus` spec wiring for “raw” ELF targets that are not using an OS-specific environment like GNU/Hurd or FreeBSD.

## Important APIs/Data Structures
The file is macro-only. The key outputs are `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LINK_SPEC`, `CC1_SPEC`, and `CC1PLUS_SPEC`. `LINK_SPEC` incorporates endianness flags, shared/static/symbolic options, the target emulation string `-maarch64elf...`, and `AARCH64_ERRATA_LINK_SPEC`. `ENDFILE_SPEC` appends `crtfastmath.o` under fast-math options for non-shared links.

## Control Flow
There is no runtime control flow. GCC’s driver spec interpreter expands these strings while building assembler, compiler, and linker command lines. Conditional `%{...}` fragments select behavior from user options such as `-static`, `-shared`, `-rdynamic`, `-mabi=ilp32`, `-mbig-endian`, and the errata flags injected through the separate errata header.

## Dependencies
This file depends on the driver-spec language understood by GCC, plus macro definitions from the broader AArch64 configuration layer, especially `AARCH64_ERRATA_LINK_SPEC` and `AARCH64_ERRATA_COMPILE_SPEC`. It assumes the bare-metal CRT object names are correct for the toolchain layout.

## Integration Points
The header is one of the subtarget configuration headers consumed by the AArch64 driver/backend configuration. It plugs directly into GCC’s driver pipeline and complements `aarch64-elf.h`, which focuses more on assembler/output conventions than driver specs.

## Risks
Spec strings are fragile because syntax errors or small quoting mistakes can silently alter driver behavior. Startup file order is also significant. The errata hook composition means this header can inherit option-suppression bugs from `aarch64-errata.h`.

## Test/Build Signals
Successful compiler builds only show macro syntax is acceptable. Better signals are driver tests that inspect `-dumpspecs` or emitted link lines for static/shared, endian, and ILP32 combinations, plus bare-metal link tests that confirm the expected CRT objects and `crtfastmath.o` insertion.
