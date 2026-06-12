# Research: sources/gcc/libgcc/config/i386/elf-lib.h

## Purpose
Defines the x86 ELF helper macro used by crtstuff to recover the GOT-relative base for data-relative relocations on 32-bit ELF x86.

## Important APIs/Data Structures
- `CRT_GET_RFIB_DATA(BASE)` emits a call/pop sequence plus `_GLOBAL_OFFSET_TABLE_` adjustment to compute the GOT base.

## Control Flow
The macro calls a local label, pops the return address into a register, and then adds the linker-resolved GOT displacement so crtstuff code can recover the relocation base at runtime.

## Dependencies
Depends on 32-bit x86 ELF PIC/GOT conventions and on crtstuff using this macro while building relocation support.

## Integration Points
This header is consumed by startup/runtime code that needs a correct data-relative relocation base on ELF x86.

## Risks
Assembler-encoding sensitivity is the main risk; the file even documents a historical GAS bug that shaped the chosen register constraint.

## Test/Build Signals
Build signal is successful macro expansion inside crtstuff. Runtime signal is correct data-relative relocation setup in position-independent startup code.
