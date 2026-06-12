# Research: sources/gcc/gcc/config/sh/elf.h

## Purpose
This header defines the baseline SH ELF target personality. It tells the generic SH backend that the object format is ELF, selects DWARF2 debugging defaults, and wires assembler, linker, startup, and libc specs for ELF-based systems.

## Important APIs/Data Structures
- Format and debug macros: `TARGET_ELF`, `DWARF2_DEBUGGING_INFO`, `PREFERRED_DEBUGGING_TYPE`, and `DWARF2_ASM_LINE_DEBUG_INFO`.
- ABI type overrides: `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, `SIZE_TYPE`, and `PTRDIFF_TYPE`.
- Toolchain-spec hooks: `ASM_SPEC`, `LINK_SPEC`, `LINK_EMUL_PREFIX`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `LIB_SPEC`.
- Output helpers: `DEBUGGER_REGNO` and `ASM_GENERATE_INTERNAL_LABEL`.

## Control Flow
- The file is declarative: once included, later GCC driver and backend code see ELF-specific defaults.
- Endianness determines `LINK_EMUL_PREFIX`, choosing little-endian or big-endian ELF emulation strings.
- Startup and endfile specs select `crt1/crti/crtbegin` and `crtend/crtn` variants depending on shared versus non-shared linking.

## Dependencies
- Depends on SH-wide macros such as `SH_ASM_SPEC`, `SH_LINK_SPEC`, `TARGET_ENDIAN_DEFAULT`, and `SH_DEBUGGER_REGNO`.
- Relies on generic ELF support from GCC headers such as `elfos.h`.
- Assumes runtime startup files and `-lc` are available for the target sysroot.

## Integration Points
- Acts as the base layer for more specialized SH OS headers like `linux.h` and `netbsd-elf.h`.
- Connects the generic SH backend to ELF-specific debugging, symbol naming, linker emulation, and startup object conventions.

## Risks
- Startup and link specs are toolchain-contract sensitive; mismatches show up only at link time.
- Because `LINK_EMUL_PREFIX` is endianness-derived, include-order mistakes around `TARGET_ENDIAN_DEFAULT` can produce the wrong emulation.
- This file intentionally undefines `ASM_OUTPUT_CASE_LABEL` from `elfos.h`, so backend code that assumed the default ELF case-label behavior could regress.

## Test/Build Signals
- Cross builds should verify both big-endian and little-endian ELF configurations resolve the expected linker emulation.
- Link tests should confirm the correct `crt*.o` objects and libc are selected for shared and non-shared links.
- Debug-info tests should validate DWARF2 emission and debugger register numbering.
