# Research: sources/gcc/gcc/config/mips/elf.h

## Purpose
This header defines basic ELF-target customizations for `mips*-elf` configurations.

## Important APIs/Data Structures
- Overrides `ASM_OUTPUT_DEF` with MIPS-compatible `.set`-free symbol alias emission.
- Redirects object declaration hooks to `mips_declare_object_name` and `mips_finish_declare_object`.
- Clears `LIB_SPEC`.
- Sets `STARTFILE_SPEC` to `crti` plus `crtbegin`, and `ENDFILE_SPEC` to `crtend` plus `crtn`.

## Control Flow
This is a declarative override layer. GCC's assembler-output and driver logic uses these macros when building ELF-target MIPS code and link lines.

## Dependencies
- Depends on MIPS backend helpers `mips_declare_object_name` and `mips_finish_declare_object`.
- Assumes the assembler does not support the usual `.set foo,bar` pattern for symbol aliases.

## Integration Points
- Integrates with assembly emission for object aliases and declarations.
- Integrates with the driver's startup/teardown CRT object selection.

## Risks
- These macros define baseline ELF behavior. Incorrect startup files or alias syntax would break bare-metal or embedded target linking.
- The file intentionally leaves library choice to the linker script, which means runtime assumptions live outside this header.

## Test/Build Signals
Signals include correct assembly syntax for symbol definitions and successful links using the expected `crt*` objects on `mips*-elf` targets.
