# Research: sources/gcc/libgcc/config/frv/elf-lib.h

## Purpose
This header provides a tiny FR-V ELF/FDPIC runtime macro used by startup code to obtain the GOT base when needed.

## Important APIs/Data Structures
- Defines `CRT_GET_RFIB_DATA(dbase)` under `__FRV_FDPIC__`, setting `dbase` from `_GLOBAL_OFFSET_TABLE_`.

## Control Flow
- No runtime function bodies; the macro expands inline where used.

## Dependencies
- Depends on FDPIC mode and the linker-provided `_GLOBAL_OFFSET_TABLE_` symbol.

## Integration Points
- Intended for FR-V runtime/startup code that must locate relocation fixup information in FDPIC mode.

## Risks
- Very small, but incorrect GOT-base acquisition would break FDPIC relocation behavior broadly.

## Test/Build Signals
- Build signal is successful use in FDPIC-mode runtime code.
- Runtime validation requires FDPIC relocation/startup tests.
