# Research: sources/gcc/libgcc/config/mips/mips16.S

## Purpose
This large assembly file provides the MIPS16 hard-float support stubs that let MIPS16 code use floating-point operations while still speaking the soft-float calling convention. It is the ABI bridge between compact instruction encoding on the caller side and real FPU instructions on the callee side.

## Important APIs/Data Structures
It defines a macro-generated family of `__mips16_*` helpers for arithmetic, comparisons, conversions, and complex return handling. Important internal building blocks are the argument-move and return-move macros, plus compile-time controls from "gnustack.h", "auto-host.h" and STARTFN, ENDFN, RET, ARG1, ARG2, MERGE_GPRf, and 42 more.

## Control Flow
The file is dominated by macros that move arguments between GPRs and FPRs, execute the requested floating-point instruction, and move the result back into the ABI-mandated general-purpose registers. Many helpers are single straight-line sequences, while the compile-time guards exclude the entire file for microMIPS, soft-float, or ISA revision 6 builds where these bridges are unnecessary.

## Dependencies
It depends on target ABI macros such as `_MIPS_SIM`, `__mips_fpr`, endianness, and ISA revision, as well as headers `gnustack.h` and `auto-host.h`.

## Integration Points
The MIPS backend references these helpers when compiling MIPS16 hard-float code that cannot use inline FPU calling conventions directly. The symbol names and register marshaling rules therefore have to match both GCC's code generation and the system ABI.

## Risks
This file is easy to break because small changes in register packing, endianness handling, or FPR width assumptions can corrupt arguments silently. It also carries a large matrix of target-condition branches that typical test coverage only samples partially.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
