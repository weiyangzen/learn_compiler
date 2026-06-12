# Research: sources/gcc/gcc/config/i386/kopensolaris-gnu.h

## Purpose
This header supplies the GNU/OpenSolaris linker emulation constant for the 32-bit i386 GNU-user configuration. It is effectively a parameter stub used by broader target-spec logic.

## Important APIs/Data Structures
The only exported item is `GNU_USER_LINK_EMULATION`, set to `elf_i386`. There are no local data structures or inline APIs.

## Control Flow
No runtime or compile-time branching happens inside this header. Its macro is expanded by shared target-spec code elsewhere when linker options are constructed.

## Dependencies
It depends on the surrounding GNU-user target machinery that knows how to consume `GNU_USER_LINK_EMULATION`. Without that external framework, this file has no standalone effect.

## Integration Points
The header integrates as one OS-specific input into the x86 GNU-user configuration family. It keeps the OpenSolaris flavor separate from Linux, kFreeBSD, and other targets while reusing common spec logic.

## Risks
The small size makes the file easy to overlook, but a wrong emulation string would still break linking. Because there is only one macro, any downstream assumption about additional OpenSolaris policy must be handled elsewhere.

## Test/Build Signals
Validation is mainly compile/link-driver inspection for the correct emulation string. Cross-target configuration tests are sufficient unless more OpenSolaris-specific logic is added around it.
