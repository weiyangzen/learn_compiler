# Research: sources/gcc/libgcc/config/msp430/lib2mul.c

## Purpose
This file selects which MSP430 software multiplication helpers should be emitted depending on the configured hardware-multiply model. It fills in the gaps left by hardware-specific libraries and supplies widening multiply support where needed.

## Important APIs/Data Structures
Local functions include __muldi3, __mspabi_mpysll, __mspabi_mpyull. The file also uses configuration macros C3B, C3, UINT_TYPE, BITS_MINUS_1, NAME_MODE and includes "msp430-mul.h" to generate generic multiply helpers from shared templates.

## Control Flow
At compile time, `MUL_NONE`, `MUL_16`, and the other model macros choose among three strategies: instantiate software `__muldi3`, provide explicit widening multiply wrappers, or include the shared narrow multiply template. The emitted software routines use standard multiword or shift-add multiplication rather than target-specific instructions.

## Dependencies
It depends on libgcc integer mode typedefs, the shared `msp430-mul.h` template, and the target's selected hardware multiplier model.

## Integration Points
This file is one of the main switches that keep the MSP430 multiply helper set coherent across pure-software and hardware-assisted library variants.

## Risks
The conditional compilation matrix is the main hazard. A wrong selection can either duplicate symbols with the hardware library or leave required entry points undefined.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
