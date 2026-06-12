# Research: sources/gcc/gcc/config/c6x/elf.h

## Purpose
This header supplies the bare-metal ELF runtime profile for C6X. It adjusts startup files, end files, libraries, and linker-spec behavior for the non-Linux `tic6x-*-elf` target.

## Important APIs/Data Structures
The file exposes four key macros: `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LIB_SPEC`, and `LINK_SPEC`. These are driver-facing interfaces that define how GCC constructs the link line for final executables.

## Control Flow
During driver expansion, `STARTFILE_SPEC` optionally injects `crt0` for `-msim` and always adds the normal init objects. `LIB_SPEC` switches between simulator-oriented grouped linking with `-lsim` and a default `-lc` path. `ENDFILE_SPEC` appends `crtend` and `crtn`. `LINK_SPEC` inherits the common endian selection from `elf-common.h`.

## Dependencies
This header assumes `elf-common.h` has already defined `ENDIAN_LINK_SPEC`, and it relies on GCC’s standard crt/linker driver machinery. It is paired with the `tic6x-*-elf` target entry in `config.gcc`.

## Integration Points
`config.gcc` attaches `c6x/elf.h` to the `tic6x-*-elf` target alongside `elfos.h` and `c6x/elf-common.h`. The emitted link line must remain compatible with the rest of the C6X ABI setup in `c6x.cc`, especially ABI attributes and unwind conventions.

## Risks
The header is small but policy-heavy. The `-msim` compatibility path is easy to neglect, and changes to crt object naming or simulator library grouping could silently break toolchain integration. Because this logic is encoded as driver spec strings, validation generally happens only during target linking.

## Test/Build Signals
This file participates only in the bare-metal `tic6x-*-elf` configuration path recorded in `config.gcc`. Problems surface during final link steps, especially simulator builds or startfile/lib ordering checks. No file-local tests are present in the inspected subset.
