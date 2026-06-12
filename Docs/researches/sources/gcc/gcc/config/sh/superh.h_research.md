# Research: sources/gcc/gcc/config/sh/superh.h

## Purpose
This header specializes the generic SH target for the `superh` vendor configuration, mainly by redefining default linker, preprocessor, assembler, library, and startfile specs for the SuperH ELF board/runtime environment.

## Important APIs/Data Structures
- Spec overrides: `LINK_EMUL_PREFIX`, `SUBTARGET_LINK_SPEC`, `SUBTARGET_EXTRA_SPECS`, `SUBTARGET_CPP_SPEC`, `SUBTARGET_ASM_SPEC`, `SUBTARGET_ASM_RELAX_SPEC`, `CC1_SPEC`, `CC1PLUS_SPEC`, `LIB_SPEC`, and `STARTFILE_SPEC`.
- Extra spec keys such as `board_link`, `asruntime`, `cppruntime`, `cc1runtime`, `ldruntime`, and `libruntime`.
- Endianness-conditioned linker-spec selection based on `TARGET_ENDIAN_DEFAULT`.

## Control Flow
The file does not define executable code; instead it layers preprocessor and driver specs over `sh.h`. During driver argument expansion, GCC substitutes the extra spec fragments, injects simulator or board defaults, chooses endianness flags, adds SH4 ISA hints, and selects start files and libraries appropriate for the SuperH runtime.

## Dependencies
It depends entirely on the macro contract exported by `sh.h` and on GNU ld/newlib style runtime components such as `crt1*.o`, `libgloss`, and board specs files passed through `-specs=`. The comments also assume SH4-only configuration and little-endian defaults established earlier by `config.gcc`.

## Integration Points
This header is meant to override `sh.h` in a configured SuperH toolchain. It shapes the GCC driver-visible command lines for preprocessing, assembly, linking, and runtime object selection without changing backend code generation logic.

## Risks
Because behavior is encoded in composed spec strings, missing board specs or mismatched runtime objects can produce late link failures. The configuration also assumes specific startup symbols (`_start`, `_stack`) and runtime library availability, so portability outside the intended simulator/board environment is fragile.

## Test/Build Signals
Validation is mostly through driver and linker behavior: preprocessor macros for embedded builds, emitted assembler ISA flags, selected startup objects, and successful links against the expected C library and `libgloss`. Build regressions would appear as bad spec expansion or missing runtime pieces rather than compiler internal errors.
