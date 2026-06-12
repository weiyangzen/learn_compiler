# Research: sources/gcc/libgcc/config/msp430/epilogue.S

## Purpose
This file provides a family of shared MSP430 function epilogues. The compiler can branch to these entry points instead of inlining identical register-pop sequences into every function.

## Important APIs/Data Structures
The exported symbols are __mspabi_func_epilog_7, __mspabi_func_epilog_6, __mspabi_func_epilog_5, __mspabi_func_epilog_4, __mspabi_func_epilog_3, __mspabi_func_epilog_2, and 1 more. They are arranged as fall-through labels so each entry point pops a different number of callee-saved registers before returning.

## Control Flow
Control flow is a staircase: `__mspabi_func_epilog_7` falls through all later labels, while smaller-numbered epilogues start deeper in the sequence. After the required pops, the helper returns with `RET` or `RETA` depending on the code model.

## Dependencies
It depends on the MSP430 EABI naming convention and on the compiler knowing exactly which label corresponds to which saved-register count.

## Integration Points
MSP430 code generation can tail-branch into these helpers when emitting compact prologue/epilogue support.

## Risks
This pattern saves code size, but the fall-through structure means the label order is semantically important. A single misplaced pop would corrupt every caller that uses the shared epilogue.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
