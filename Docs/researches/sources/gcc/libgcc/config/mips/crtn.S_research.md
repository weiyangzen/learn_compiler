# Research: sources/gcc/libgcc/config/mips/crtn.S

## Purpose
This file supplies the closing epilogues for the MIPS `.init` and `.fini` section chains. It restores the return address and stack pointer that `crti.S` saved.

## Important APIs/Data Structures
The important symbols are the terminating `init` and `fini` labels inside the `.init` and `.fini` sections. The `RA` macro abstracts whether the return register is `$31` or `$7` for MIPS16.

## Control Flow
Each fragment loads the saved return address, tears down the frame created by `crti.S`, and jumps back to the caller. The 32-bit and 64-bit paths differ only in load size and stack adjustment.

## Dependencies
It includes `gnustack.h` and must be linked after all middle `.init` and `.fini` contributions so it is the terminal return path for each section.

## Integration Points
This is the closing pair to `crti.S`. Executable startup, constructor dispatch, and finalizer dispatch all depend on the combined stack discipline of the two files.

## Risks
If this file is not last in the crt sequence, later fragments could become unreachable. Its hardcoded frame offsets must remain in lockstep with `crti.S`.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
