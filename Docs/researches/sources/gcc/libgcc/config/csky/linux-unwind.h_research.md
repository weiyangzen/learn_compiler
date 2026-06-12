# Research: sources/gcc/libgcc/config/csky/linux-unwind.h

## Purpose
This header adds Linux signal-frame unwinding support for C-SKY. It pattern-matches the kernel's `rt_sigreturn` trampoline and translates the saved `sigcontext` register image into DWARF2 frame-state records.

## Important APIs/Data Structures
Key structs/types: struct sigcontext *sc;, struct rt_sigframe, struct siginfo *pinfo;. Notable macros/constants: TRAP0_V1, MOVI_R1_119_V1, MOVI_R1_127_V1, ADDI_R1_32_V1, ADDI_R1_14_V1, ADDI_R1_12_V1, TRAP0_V2_PART0, TRAP0_V2_PART1, MOVI_R7_119_V2_PART0, MOVI_R7_119_V2_PART1.

## Control Flow
The fallback frame-state hook first pattern-matches the instruction sequence at the return address to confirm a Linux `rt_sigreturn` trampoline. Once recognized, it derives the `sigcontext` location from the signal frame, computes a new CFA from the saved user stack pointer, and fills the DWARF register-save table with offsets for general registers, link register, TLS slot, and saved PC.

## Dependencies
Direct includes: #include <signal.h>, #include <asm/unistd.h>.

## Integration Points
This file is included by other target libgcc sources rather than linked as an object on its own. Its integration point is the build configuration: when the corresponding target sources are compiled, the macros or inline helpers here change symbol names, data layout, arithmetic policy, or code-generation conventions.

## Risks
Unwind metadata decoding is brittle: a wrong register number, stack offset, or opcode interpretation can turn exceptions/backtraces into crashes or corrupted state.

## Test/Build Signals
Primary validation signal is passing exception-handling, forced-unwind, backtrace, and signal-frame unwind tests for the target.
