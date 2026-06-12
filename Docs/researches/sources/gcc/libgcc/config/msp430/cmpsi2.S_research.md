# Research: sources/gcc/libgcc/config/msp430/cmpsi2.S

## Purpose
This assembly file implements signed and unsigned 32-bit comparison helpers for MSP430. The return convention matches libgcc's compare-helper protocol rather than C booleans.

## Important APIs/Data Structures
The exported routines are __cmpsi2, __ucmpsi2, .L_greater_than, .L_less_than, .L_compare_low, .L_top_bit_set_in_A. Arguments are passed in register pairs `r12:r13` and `r14:r15`, and the result is returned in `r12` as `0` for less-than, `1` for equal, and `2` for greater-than.

## Control Flow
`__cmpsi2` compares the high word first and falls back to the low word only on equality. `__ucmpsi2` inspects the sign bits to distinguish unsigned ordering cases cheaply, then branches into the signed compare path when the high-bit situation allows it.

## Dependencies
The file depends only on MSP430 calling conventions and the `RETA` versus `RET` distinction for large-memory builds.

## Integration Points
Generated code and generic libgcc arithmetic helpers use these routines when they need a standardized 32-bit compare result on a 16-bit machine.

## Risks
Unsigned compare reuse of the signed routine is compact but subtle. Any misunderstanding of carry or sign-flag behavior would only show up in edge cases around the top bit.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
