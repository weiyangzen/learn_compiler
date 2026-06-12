# Research: sources/gcc/libgcc/config/msp430/msp430-mul.h

## Purpose
This header is the shared software multiply template used by MSP430 helper-instantiation files. It supplies a compact shift-add algorithm for whichever integer width the including file selects.

## Important APIs/Data Structures
The defined helper is C3 and it relies on the including file to provide the `UINT_TYPE`, `NAME_MODE`, and `C3` macros.

## Control Flow
The generated multiply routine initializes an accumulator to zero and then iterates over the multiplier bits. Whenever the low bit of the multiplier is set, it adds the current multiplicand, then shifts the multiplicand left and the multiplier right.

## Dependencies
The header is parameterized by the including translation unit. Despite the copied RL78 comment banner, the surrounding use in this work item is through MSP430-specific instantiation files.

## Integration Points
MSP430 `lib2mul.c` includes this header to generate narrow software multiply helpers when hardware-backed versions are unavailable or incomplete.

## Risks
The implementation is generic and easy to understand, but it inherits the usual risk of template headers: an apparently tiny change affects every inclusion site. The misleading comment provenance can also confuse maintainers.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
